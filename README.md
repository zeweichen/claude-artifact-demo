# Claude Artifact Demo

A web application that demonstrates AI-powered artifact rendering — code, HTML, SVGs, Mermaid diagrams, and React components — displayed in a side panel alongside a chat interface connected to the Claude Sonnet API. Also serves as a teaching tool for web application programming techniques.

## Features

- Chat interface with streaming Claude Sonnet API responses
- Artifact rendering panel (code, HTML, SVG, Mermaid, React) similar to claude.ai
- Persistent conversation history (server-side SQLite)
- Export/download conversations as JSON or Markdown
- Conversation management (create, rename, delete)

## Tech Stack

- **Framework**: Next.js 14+ (App Router)
- **API**: Next.js API routes proxying to Claude API (key never exposed to browser)
- **Database**: SQLite via better-sqlite3
- **Styling**: Tailwind CSS
- **Language**: TypeScript

## Getting Started

```bash
npm install
cp .env.local.example .env.local  # Add your ANTHROPIC_API_KEY
npm run dev
```

## Documentation

- [PRD.md](PRD.md) — Product requirements and feature spec
- [Design.md](Design.md) — Technical architecture and implementation plan

## Origin

The idea was suggested by Claude in a previous chat session:

> **Claude**: I can build you a polished chat interface artifact that demonstrates the Claude Sonnet API hookup, with the chat history exportable as a downloadable JSON/text file, or I could use persistent storage to save chat history across sessions. What would you prefer?
>
> **Answer**: Both — persistent storage + an export/download button.
