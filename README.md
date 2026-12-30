# PIHU V1 — Frontend concept

A responsive, installable-web-app starter interface for PIHU. Includes the home dashboard, avatar, chat preview, Patwari Knowledge Vault concept, work tools, tasks and settings.

## Run locally
Open `index.html` in a modern browser. For PWA install/service-worker testing, serve this folder from localhost or HTTPS.

## Current prototype limitations
- Chat uses a local placeholder response; no AI provider is connected.
- Voice input uses browser speech recognition when supported; it is not a background wake-word service.
- No database, authentication, cloud sync, file processing, or ChatGPT conversation import is connected.
- Never place an OpenAI API key in frontend files. The next development stage needs a secure backend, authentication, database, and an explicit user-controlled import flow for Patwari-only conversations.
