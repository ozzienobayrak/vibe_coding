# SKILLS.md

This file stores reusable prompt patterns for building `Spark Chat`.

Use these prompts as working recipes while generating the project.

## 1. Scaffold The App

Use when creating the initial project structure.

Prompt:

```text
Create the smallest clean Next.js + TypeScript + Tailwind app for a project called Spark Chat.

Requirements:
- App Router
- responsive layout
- simple file structure
- one main page
- easy local setup
- no auth
- no database

Return:
1. the file structure
2. the initial implementation
3. the run instructions
```

## 2. Build The Chat UI

Use when the base app exists and the interface needs to be created.

Prompt:

```text
Build a polished chatbot interface for Spark Chat.

Include:
- top header
- empty state
- message list
- user and assistant bubbles
- composer with textarea and send button
- starter prompt chips
- strong mobile layout

Constraints:
- keep it simple
- make it feel product-like
- avoid unnecessary dependencies
```

## 3. Add The Mock Chat Backend

Use when wiring the app so it works without external APIs.

Prompt:

```text
Add a simple /api/chat endpoint for Spark Chat.

Requirements:
- accept a conversation payload
- return a mocked assistant reply
- keep the implementation easy to understand
- no external API keys required
- responses should feel realistic enough for a demo

Also update the frontend to call this endpoint.
```

## 4. Improve The Visual Design

Use when the app works but still feels generic.

Prompt:

```text
Polish the visual design of Spark Chat without increasing scope.

Focus on:
- typography
- spacing
- color system
- empty state quality
- message readability
- mobile fit

Do not:
- redesign into multiple pages
- add new product features
- introduce heavy UI libraries unless clearly needed
```

## 5. Review Before Stopping

Use near the end of the build.

Prompt:

```text
Review Spark Chat like a strict shipping reviewer.

Check for:
- broken send flow
- poor mobile layout
- inaccessible controls
- unclear empty state
- inconsistent styling
- setup issues
- unnecessary complexity

Return:
1. critical fixes
2. optional polish items
3. what is good enough to ship for a class demo
```
