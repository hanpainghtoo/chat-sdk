# Chat SDK

Lightweight, extensible SDK for building chat and conversational applications. Provides client libraries, real-time streaming, and utilities for managing sessions, messages, and integrations.

## Features
- Send/receive messages (sync & streaming)
- Session & user management
- Pluggable transport adapters (WebSocket, HTTP, gRPC)
- Simple auth & retry policies
- Small, well-documented API surface

## Requirements
- Node.js >= 14 (for JS)
- Environment variable: `CHAT_SDK_API_KEY`

## Installation
Node (npm)
```bash
npm install @hanpainghtoo/chat-sdk
```

## Quickstart (Node.js)
```js
const { ChatClient } = require('@hanpainghtoo/chat-sdk');

const client = new ChatClient({ apiKey: process.env.CHAT_SDK_API_KEY });
const session = await client.createSession({ userId: 'user-123' });

const reply = await client.sendMessage(session.id, { text: 'Hello, world!' });
console.log(reply.text);
```

## Core API (overview)
- createSession({ userId, meta })
- sendMessage(sessionId, message) → message
- streamMessages(sessionId, onMessage) → stream
- listSessions(filter) → [session]
- closeSession(sessionId)

Refer to package docs for full types and options.

## Configuration
- CHAT_SDK_API_KEY — API key
- CHAT_SDK_ENDPOINT — optional custom endpoint
- CHAT_SDK_TIMEOUT — request timeout (ms)

## Examples
See /examples for common flows: bot, customer chat, live agent handoff.

## Contributing
Contributions welcome. Fork, create a branch, add tests, and open a PR. Follow the code style and include changelog entries.

## License
MIT © Han Paing Htoo