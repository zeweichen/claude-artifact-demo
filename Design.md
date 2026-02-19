# Technical Design: Claude Artifact Demo

## 1. Architecture Overview

The application is a **Next.js 14+** project using the App Router. It follows a simple two-panel SPA architecture:

```
Browser                          Server (Next.js)
+---------------------------+    +---------------------------+
|  React SPA                |    |  API Routes               |
|  - Chat panel (left)      |--->|  POST /api/chat (stream)  |---> Claude API
|  - Artifact panel (right) |    |  GET/POST/PATCH/DELETE     |
|  - Sidebar (conversations)|    |    /api/conversations      |
+---------------------------+    |  GET /api/export/:id       |
                                 |                           |
                                 |  SQLite (better-sqlite3)  |
                                 +---------------------------+
```

**Key architectural decisions**:

- **Server-side API proxy**: The Claude API key lives only on the server. The browser calls Next.js API routes, which forward requests to Claude.
- **Streaming via Server-Sent Events (SSE)**: The `/api/chat` route streams Claude's response to the browser using SSE, so tokens appear in real time.
- **SQLite with better-sqlite3**: Synchronous, zero-config database. Good for a single-user demo. No ORM — raw SQL with a thin helper module for clarity.
- **No external state management library**: React Context + `useReducer` is sufficient for this scope.

---

## 2. Project Structure

```
claude-artifact-demo/
├── app/
│   ├── layout.tsx                # Root layout with providers
│   ├── page.tsx                  # Main page (redirects to /chat)
│   ├── chat/
│   │   ├── page.tsx              # Chat page shell
│   │   └── [conversationId]/
│   │       └── page.tsx          # Chat page for a specific conversation
│   ├── api/
│   │   ├── chat/
│   │   │   └── route.ts          # POST: stream chat with Claude
│   │   ├── conversations/
│   │   │   ├── route.ts          # GET: list, POST: create
│   │   │   └── [id]/
│   │   │       ├── route.ts      # GET: single, PATCH: rename, DELETE
│   │   │       └── export/
│   │   │           └── route.ts  # GET: export as JSON or Markdown
│   │   └── artifacts/
│   │       └── [id]/
│   │           └── route.ts      # GET: fetch a single artifact
├── components/
│   ├── chat/
│   │   ├── ChatPanel.tsx         # Main chat area (message list + input)
│   │   ├── MessageList.tsx       # Scrollable message list
│   │   ├── MessageBubble.tsx     # Single message (user or assistant)
│   │   ├── ChatInput.tsx         # Text area + send button
│   │   └── StreamingIndicator.tsx
│   ├── artifacts/
│   │   ├── ArtifactPanel.tsx     # Right-side panel container
│   │   ├── ArtifactTabs.tsx      # Tab bar for multiple artifacts
│   │   ├── CodeArtifact.tsx      # Syntax-highlighted code
│   │   ├── HtmlArtifact.tsx      # Sandboxed iframe for HTML
│   │   ├── SvgArtifact.tsx       # Inline SVG render
│   │   ├── MermaidArtifact.tsx   # Mermaid diagram render
│   │   └── ReactArtifact.tsx     # Sandboxed iframe with React
│   ├── sidebar/
│   │   ├── Sidebar.tsx           # Conversation list sidebar
│   │   └── ConversationItem.tsx  # Single conversation row
│   └── ui/
│       ├── Button.tsx
│       ├── IconButton.tsx
│       └── Modal.tsx
├── lib/
│   ├── db.ts                     # Database initialization + helpers
│   ├── claude.ts                 # Claude API client wrapper
│   ├── artifacts.ts              # Artifact parsing / extraction
│   └── types.ts                  # Shared TypeScript types
├── contexts/
│   └── ChatContext.tsx            # React context for chat state
├── public/
│   └── favicon.ico
├── data/                         # SQLite database file (gitignored)
│   └── chat.db
├── package.json
├── tsconfig.json
├── next.config.js
├── .env.local                    # ANTHROPIC_API_KEY (gitignored)
├── .gitignore
├── PRD.md
├── Design.md
└── README.md
```

---

## 3. Frontend Design

### 3.1 Layout

The main page uses a three-column flexbox/grid layout:

```
+----------+-------------------+-------------------+
|          |                   |                   |
| Sidebar  |   Chat Panel      |  Artifact Panel   |
| (250px)  |   (flex: 1)       |  (flex: 1 or 0)   |
|          |                   |                   |
+----------+-------------------+-------------------+
```

- **Sidebar**: Fixed width (250px), collapsible on mobile. Lists conversations.
- **Chat panel**: Fills remaining space. Contains message list and input area.
- **Artifact panel**: Opens when an artifact is present. Splits horizontal space roughly 50/50 with the chat panel. When closed, the chat panel takes full width.

On screens narrower than 768px:
- The sidebar becomes a hamburger-menu drawer.
- The artifact panel becomes a bottom sheet or fullscreen overlay.

### 3.2 Component Hierarchy

```
layout.tsx
└── ChatContext.Provider
    └── page.tsx (chat/[conversationId])
        ├── Sidebar
        │   └── ConversationItem (mapped)
        ├── ChatPanel
        │   ├── MessageList
        │   │   └── MessageBubble (mapped)
        │   │       └── Markdown renderer
        │   ├── StreamingIndicator
        │   └── ChatInput
        └── ArtifactPanel
            ├── ArtifactTabs
            └── <ArtifactRenderer> (one of:)
                ├── CodeArtifact
                ├── HtmlArtifact
                ├── SvgArtifact
                ├── MermaidArtifact
                └── ReactArtifact
```

### 3.3 State Management

A single `ChatContext` using `useReducer` manages all client-side state:

```typescript
interface ChatState {
  conversations: ConversationSummary[];   // sidebar list
  activeConversationId: string | null;
  messages: Message[];                     // messages for active conversation
  artifacts: Artifact[];                   // artifacts for active conversation
  activeArtifactId: string | null;         // currently displayed artifact
  isStreaming: boolean;
  error: string | null;
}

type ChatAction =
  | { type: 'SET_CONVERSATIONS'; payload: ConversationSummary[] }
  | { type: 'SET_ACTIVE_CONVERSATION'; payload: string }
  | { type: 'ADD_MESSAGE'; payload: Message }
  | { type: 'APPEND_STREAM_CHUNK'; payload: string }
  | { type: 'FINISH_STREAM'; payload: { messageId: string; artifacts: Artifact[] } }
  | { type: 'SET_ACTIVE_ARTIFACT'; payload: string }
  | { type: 'SET_ERROR'; payload: string | null }
  | { type: 'DELETE_CONVERSATION'; payload: string }
  | { type: 'RENAME_CONVERSATION'; payload: { id: string; title: string } };
```

No Redux or Zustand. The reducer lives in `contexts/ChatContext.tsx` and wraps the root layout.

### 3.4 Streaming Responses

The client sends a `POST` to `/api/chat` and reads the response as a `ReadableStream`:

```typescript
const response = await fetch('/api/chat', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({ conversationId, message: userMessage }),
});

const reader = response.body!.getReader();
const decoder = new TextDecoder();

while (true) {
  const { done, value } = await reader.read();
  if (done) break;
  const chunk = decoder.decode(value);
  dispatch({ type: 'APPEND_STREAM_CHUNK', payload: chunk });
}
```

As chunks accumulate, the `MessageBubble` for the assistant re-renders with the growing text. Artifact detection runs on the accumulated text after the stream finishes (see Section 6).

---

## 4. Backend Design

### 4.1 API Route: POST /api/chat

**Purpose**: Proxy a user message to Claude and stream the response back.

**Request body**:
```json
{
  "conversationId": "uuid-string",
  "message": "User's message text"
}
```

**Flow**:
1. Load conversation history from SQLite (all messages for this conversation).
2. Append the new user message to the database.
3. Build the `messages` array for the Claude API (alternating user/assistant).
4. Call `anthropic.messages.create()` with `stream: true`.
5. Pipe the stream as SSE to the client (`Transfer-Encoding: chunked`).
6. When the stream completes, save the full assistant message to the database.
7. Parse the assistant message for artifacts and save them to the artifacts table.
8. Return the final message ID and artifact IDs in a closing SSE event.

**System prompt** (hardcoded):
```
You are a helpful assistant. When you produce code, HTML, SVGs, Mermaid
diagrams, or React components, wrap them in <artifact> tags with the appropriate
type attribute so they can be rendered in the artifact panel.
```

### 4.2 API Routes: Conversations CRUD

| Method | Path | Description |
|--------|------|-------------|
| GET | `/api/conversations` | List all conversations (id, title, updatedAt). Ordered by `updated_at DESC`. |
| POST | `/api/conversations` | Create a new conversation. Returns `{ id, title, createdAt }`. |
| GET | `/api/conversations/[id]` | Get a single conversation with all messages and artifacts. |
| PATCH | `/api/conversations/[id]` | Rename a conversation. Body: `{ title }`. |
| DELETE | `/api/conversations/[id]` | Delete a conversation and its messages/artifacts (cascade). |

### 4.3 API Route: Export

| Method | Path | Description |
|--------|------|-------------|
| GET | `/api/conversations/[id]/export?format=json` | Download conversation as JSON. |
| GET | `/api/conversations/[id]/export?format=markdown` | Download conversation as Markdown. |

**JSON format**: Raw structured data including messages and artifacts.

**Markdown format**:
```markdown
# Conversation: <title>

## User
<user message>

## Assistant
<assistant message with artifacts as fenced code blocks>
```

The response uses `Content-Disposition: attachment` to trigger a browser download.

### 4.4 Claude API Integration

The server-side Claude client is a thin wrapper in `lib/claude.ts`:

```typescript
import Anthropic from '@anthropic-ai/sdk';

const anthropic = new Anthropic({
  apiKey: process.env.ANTHROPIC_API_KEY!,
});

export async function* streamChat(messages: { role: string; content: string }[]) {
  const stream = anthropic.messages.stream({
    model: 'claude-sonnet-4-20250514',
    max_tokens: 4096,
    system: SYSTEM_PROMPT,
    messages,
  });

  for await (const event of stream) {
    if (event.type === 'content_block_delta' && event.delta.type === 'text_delta') {
      yield event.delta.text;
    }
  }
}
```

The API key is read from `process.env.ANTHROPIC_API_KEY`, configured in `.env.local` (gitignored).

---

## 5. Database Schema

Using **better-sqlite3** directly (no ORM) for transparency and simplicity.

### Tables

```sql
CREATE TABLE conversations (
  id          TEXT PRIMARY KEY,
  title       TEXT NOT NULL DEFAULT 'New conversation',
  created_at  TEXT NOT NULL DEFAULT (datetime('now')),
  updated_at  TEXT NOT NULL DEFAULT (datetime('now'))
);

CREATE TABLE messages (
  id              TEXT PRIMARY KEY,
  conversation_id TEXT NOT NULL REFERENCES conversations(id) ON DELETE CASCADE,
  role            TEXT NOT NULL CHECK (role IN ('user', 'assistant')),
  content         TEXT NOT NULL,
  created_at      TEXT NOT NULL DEFAULT (datetime('now'))
);

CREATE INDEX idx_messages_conversation ON messages(conversation_id, created_at);

CREATE TABLE artifacts (
  id              TEXT PRIMARY KEY,
  message_id      TEXT NOT NULL REFERENCES messages(id) ON DELETE CASCADE,
  conversation_id TEXT NOT NULL REFERENCES conversations(id) ON DELETE CASCADE,
  identifier      TEXT NOT NULL,
  type            TEXT NOT NULL,
  language        TEXT,
  title           TEXT,
  content         TEXT NOT NULL,
  created_at      TEXT NOT NULL DEFAULT (datetime('now'))
);

CREATE INDEX idx_artifacts_conversation ON artifacts(conversation_id);
CREATE INDEX idx_artifacts_message ON artifacts(message_id);
```

### Database Initialization

`lib/db.ts` opens the database on first import and runs the schema creation (using `CREATE TABLE IF NOT EXISTS`). The database file lives at `./data/chat.db`. The `data/` directory is gitignored.

```typescript
import Database from 'better-sqlite3';
import path from 'path';
import fs from 'fs';

const DB_PATH = path.join(process.cwd(), 'data', 'chat.db');

fs.mkdirSync(path.dirname(DB_PATH), { recursive: true });

const db = new Database(DB_PATH);
db.pragma('journal_mode = WAL');
db.pragma('foreign_keys = ON');

db.exec(SCHEMA_SQL);

export default db;
```

---

## 6. Artifact Rendering System

### 6.1 Detection and Extraction

Artifacts are extracted from the **complete** assistant response text after streaming finishes. The extraction logic lives in `lib/artifacts.ts`.

**Parsing approach**: A regex-based parser that finds `<artifact ...>...</artifact>` blocks.

```typescript
const ARTIFACT_REGEX = /<artifact\s+([^>]+)>([\s\S]*?)<\/artifact>/g;

interface ParsedArtifact {
  identifier: string;
  type: string;
  language?: string;
  title?: string;
  content: string;
}

export function extractArtifacts(text: string): ParsedArtifact[] {
  const artifacts: ParsedArtifact[] = [];
  let match;

  while ((match = ARTIFACT_REGEX.exec(text)) !== null) {
    const attrs = parseAttributes(match[1]);
    artifacts.push({
      identifier: attrs.identifier,
      type: attrs.type,
      language: attrs.language,
      title: attrs.title,
      content: match[2].trim(),
    });
  }

  return artifacts;
}
```

**In-stream artifact detection**: While streaming, the client performs a lightweight check on the accumulated text to detect when an `<artifact>` tag has opened. This allows the artifact panel to open early and show a loading state before the content is complete.

### 6.2 Rendering by Type

Each artifact type has a dedicated component:

**CodeArtifact** (`components/artifacts/CodeArtifact.tsx`):
- Uses `react-syntax-highlighter` with a dark theme (e.g., One Dark).
- Displays the `title` and `language` as a header.
- Includes a "Copy" button that copies the raw code to the clipboard.

**HtmlArtifact** (`components/artifacts/HtmlArtifact.tsx`):
- Renders the HTML string inside a sandboxed `<iframe>` using `srcdoc`.
- The iframe uses `sandbox="allow-scripts"` (no `allow-same-origin`).
- Includes a toggle to view the raw HTML source.

**SvgArtifact** (`components/artifacts/SvgArtifact.tsx`):
- Renders the SVG string using `dangerouslySetInnerHTML` inside a container div.
- The SVG is sanitized using DOMPurify before rendering.
- Provides a download button to save the SVG as a file.

**MermaidArtifact** (`components/artifacts/MermaidArtifact.tsx`):
- Uses the `mermaid` library to render the diagram definition into SVG.
- Calls `mermaid.render()` inside a `useEffect` hook.
- Falls back to showing the raw Mermaid text if rendering fails.

**ReactArtifact** (`components/artifacts/ReactArtifact.tsx`):
- Renders inside a sandboxed iframe.
- The iframe loads React and ReactDOM from a CDN via `srcdoc`.
- The component source is injected as a script that Babel-standalone transpiles at runtime.
- Sandbox permissions: `sandbox="allow-scripts"`.
- Error boundaries inside the iframe catch render errors and display them.

### 6.3 Sandboxing Strategy

HTML and React artifacts execute arbitrary JavaScript, so sandboxing is critical even in a demo:

- All executable artifacts render in iframes with `sandbox="allow-scripts"`.
- **No** `allow-same-origin` — this prevents the iframe from accessing the parent page's cookies, localStorage, or DOM.
- The iframe uses `srcdoc` rather than a `src` URL, so there is no separate origin to manage.
- A `Content-Security-Policy` meta tag inside the `srcdoc` restricts network requests to CDNs only (for React/Babel).

---

## 7. Key Libraries

| Library | Purpose | Why this one |
|---------|---------|-------------|
| `next` (14+) | Framework | App Router, API routes, built-in bundling |
| `@anthropic-ai/sdk` | Claude API client | Official SDK with streaming support |
| `better-sqlite3` | Database | Synchronous, fast, zero-config |
| `react-syntax-highlighter` | Code highlighting | Popular, supports many languages, easy to theme |
| `mermaid` | Diagram rendering | The standard library for Mermaid diagrams |
| `react-markdown` + `remark-gfm` | Markdown rendering | Rich Markdown with GFM tables, strikethrough, etc. |
| `dompurify` | HTML sanitization | Sanitizes SVG content before DOM insertion |
| `uuid` | ID generation | UUID v4 for database primary keys |

### Dev Dependencies

| Library | Purpose |
|---------|---------|
| `typescript` | Type safety |
| `@types/better-sqlite3` | Type definitions for SQLite |
| `tailwindcss` | Utility-first CSS for rapid UI development |
| `eslint` + `eslint-config-next` | Linting |

---

## 8. Data Flow: Sending a Message

This sequence describes the full round trip for the core operation:

```
1. User types a message and clicks Send
2. ChatInput calls dispatch({ type: 'ADD_MESSAGE', payload: userMessage })
3. ChatInput calls POST /api/chat with { conversationId, message }
4. API route:
   a. Inserts user message into messages table
   b. Loads full conversation history from DB
   c. Calls Claude API with streaming enabled
   d. For each text chunk: writes to response stream (SSE)
   e. On stream end:
      - Saves full assistant message to messages table
      - Parses artifacts from the response
      - Saves artifacts to artifacts table
      - Sends final SSE event with messageId + artifactIds
      - Updates conversation updated_at
5. Client reads stream:
   a. For each chunk: dispatch({ type: 'APPEND_STREAM_CHUNK' })
   b. MessageBubble re-renders with growing text
   c. Lightweight regex checks for <artifact> tag opening
   d. If artifact tag detected: open artifact panel with loading state
6. On stream end:
   a. dispatch({ type: 'FINISH_STREAM', payload: { messageId, artifacts } })
   b. Artifacts are rendered in the side panel
   c. First artifact is auto-selected
```

---

## 9. Error Handling

| Scenario | Handling |
|----------|---------|
| Claude API returns 4xx/5xx | Catch in API route, return error SSE event. Client shows inline error with retry button. |
| Claude API timeout | Set a 60-second timeout. On timeout, close stream and send error event. |
| Database error | Catch in API route, return 500 with error message. Log to console. |
| Malformed artifact tags | `extractArtifacts` silently skips malformed tags. The raw text remains visible in the chat message. |
| Mermaid rendering fails | Show the raw Mermaid definition text with an error banner. |
| React artifact throws | Error boundary inside the iframe catches and displays the error. |
| Network disconnection during stream | Client detects stream closure, shows "Connection lost" error with retry. |

---

## 10. Implementation Sequence

A recommended order for building the app:

| Phase | Tasks | Depends On |
|-------|-------|-----------|
| **1. Scaffold** | `npx create-next-app`, install dependencies, set up TypeScript, Tailwind, project structure | — |
| **2. Database** | Implement `lib/db.ts`, create schema, write helper functions for CRUD | Phase 1 |
| **3. API - Chat** | Implement `POST /api/chat` with Claude streaming, message persistence | Phase 2 |
| **4. Chat UI** | Build ChatPanel, MessageList, MessageBubble, ChatInput. Wire up streaming. | Phase 3 |
| **5. Conversations** | Implement conversation CRUD API routes + Sidebar UI | Phase 2 |
| **6. Artifact parsing** | Implement `lib/artifacts.ts`, save artifacts to DB | Phase 3 |
| **7. Artifact panel** | Build ArtifactPanel, ArtifactTabs, CodeArtifact | Phase 4, 6 |
| **8. Rich artifacts** | Build HtmlArtifact, SvgArtifact, MermaidArtifact, ReactArtifact | Phase 7 |
| **9. Export** | Implement export API route + download button in UI | Phase 5 |
| **10. Polish** | Responsive design, error handling, loading states, accessibility | Phase 4–9 |
