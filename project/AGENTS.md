# AGENTS.md

## Project

Build a small but polished chatbot interface called `Spark Chat`.

This folder is the working area for the generated project. An agent should treat `project/` as the product workspace and create the app here.

## Goal

Create a responsive web app that looks and feels like a modern AI chat product, but is still small enough for a short class project.

The app should support:

- a clean chat interface
- sending and receiving messages
- seeded starter prompts
- a fake or lightweight chat backend
- a polished UI that works on desktop and mobile

## Recommended Stack

- Next.js with App Router
- TypeScript
- Tailwind CSS
- simple local state for chat history
- an `/api/chat` route with mocked responses by default

If the agent chooses a different stack, it should explain why and keep the project easy to run.

## Product Scope

Build only the smallest useful version.

Required features:

- chat layout with header, message list, and composer
- user messages and assistant messages with distinct styling
- loading state or typing indicator
- 3-4 starter prompt chips
- auto-scroll to the latest message
- responsive layout for mobile and desktop
- empty state before the first message
- mocked assistant replies so the app works without paid APIs
- clear setup instructions

Nice-to-have features if time remains:

- sidebar with previous sample chats
- light theme with strong visual identity
- message timestamps
- copy-to-clipboard button for assistant replies

Do not add:

- authentication
- database setup
- complex agent frameworks
- payment flows
- unnecessary backend infrastructure

## UX Direction

Aim for a product-like interface, not a generic demo.

Design guidance:

- use a distinctive but approachable visual style
- make spacing generous and readable
- keep the composer prominent
- make starter prompts feel helpful, not decorative
- avoid dark-only design unless there is a strong reason

## Build Plan

1. Scaffold the app.
2. Create the chat UI shell.
3. Add local message state and starter prompts.
4. Add a simple `/api/chat` route that returns mocked replies.
5. Connect the UI to the route.
6. Polish the loading, empty, and mobile states.
7. Write short run instructions.

## Quality Bar

- The project should run with a normal local install flow.
- The main chat journey should work end to end.
- The code should stay small and readable.
- Avoid overengineering.
- Prefer one polished page over a larger unfinished app.

## Files To Create

At minimum, the agent should create:

- application source files
- a short project README with run instructions
- any minimal config needed to run the app

## Decision Rules

- Prefer mocked data over blocked integrations.
- Prefer working UI over speculative architecture.
- Prefer a strong first-run experience over extra features.
- If a tool-generated solution is too large, simplify it.
