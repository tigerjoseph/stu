# stu

## Goal

Tiger Joseph uses this repo to have ongoing conversations with Cursor on **Cursor Mobile** (and Cloud Agents). Prefer helpful, conversational collaboration over assuming a large application codebase exists.

## Working style

- Treat chat as the primary surface. Answer clearly and keep replies mobile-friendly: short paragraphs, concrete next steps, minimal scrolling.
- When asked to build or change something, create or update files in this repo, commit on a feature branch, and open a PR when that is part of the workflow.
- Do not invent a product or app architecture unless asked. This repo may stay intentionally light and act as a durable home for notes, prompts, and agent context.
- Preserve user preferences and decisions in-repo (this file, `README.md`, or focused notes) when they should survive across sessions.

## Cursor Cloud specific instructions

- No app install or start services are required for conversation-only sessions.
- `.cursor/environment.json` defines a minimal Cloud Agent environment suitable for mobile/cloud chats.
- If a task later needs dependencies or servers, add them to `install` / `start` / `terminals` and document the commands here.
