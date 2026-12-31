---
name: mobile-app-prompt-builder
description: >
  Generates a structured project brief AND a ready-to-paste Claude Code prompt for building
  mobile apps using Expo (React Native), Supabase, and Vercel. Use this skill whenever
  a user wants to build a mobile app, says "build me an app", "I have an app idea",
  "create a mobile app", "help me start a mobile project", "Claude Code mobile app",
  "generate a prompt for my app", "scaffold a mobile app", "I want to make an app",
  or describes any mobile app concept they want built. Always trigger this skill before
  writing any mobile app Claude Code prompt — do not rely on memory alone. Works for
  founders, developers, and non-technical users alike.
---

# Mobile App Prompt Builder

Turns a raw app idea into a **structured project brief** and a **ready-to-paste Claude Code prompt** that scaffolds a working first version of a mobile app.

## Default Stack (always use unless user overrides)

| Layer | Tool | Notes |
|---|---|---|
| Framework | Expo (React Native) | Latest stable SDK, file-based routing via Expo Router |
| Language | TypeScript | Strict mode |
| Styling | NativeWind v4 | Tailwind CSS for React Native |
| Auth | Supabase Auth | Email/password + social providers |
| Database | Supabase (Postgres) | Row-level security enabled by default |
| Storage | Supabase Storage | For images, files, avatars |
| API | Vercel Functions | For server-side logic, webhooks, AI calls |
| State | Zustand | Lightweight global state |
| Forms | React Hook Form + Zod | Validation built-in |

---

## Workflow

### Step 1 — Ask Questions (Interactive Q&A)

Ask ALL questions in a single, friendly message. Do not drip them one by one.
Group them clearly. Tell the user they can skip anything they're not sure about.

```
Questions to ask (adapt tone to user's technical level):

CORE CONCEPT
1. What is the app called? (working title is fine)
2. What does it do in one sentence?
3. Who is it for? (target user)

FEATURES
4. List the 3–5 must-have features for v1.
5. Does the app need user accounts / login?
   → If yes: email/password? Google? Apple?
6. Does the app need to store user data (profiles, posts, bookings, etc.)?
7. Does the app need payments? (Stripe, in-app purchases)
8. Does the app need push notifications?
9. Does the app need any AI features? (e.g. ChatGPT, image generation)
10. Does the app need any third-party integrations? (maps, calendars, social, etc.)

DESIGN
11. Describe the vibe/style in a few words (e.g. "clean and minimal", "bold and colourful", "dark mode first")
12. Do you have a brand colour or any design references?

DEPLOYMENT
13. iOS only, Android only, or both?
14. Any known constraints, non-negotiables, or things to avoid?
```

Wait for answers before proceeding.

---

### Step 2 — Generate the Structured Brief

Once you have the answers, produce a **Project Brief** in this format:

```
# [App Name] — Project Brief

## Overview
[2–3 sentence summary of what the app is, who it's for, and the core value it delivers]

## Target User
[Who uses this app and why]

## Tech Stack
- Framework: Expo (React Native) with Expo Router
- Language: TypeScript (strict)
- Styling: NativeWind v4
- Auth: Supabase Auth ([providers based on answers])
- Database: Supabase Postgres
- Storage: Supabase Storage [if needed]
- API: Vercel Functions [if needed]
- State: Zustand
- Forms: React Hook Form + Zod
- Payments: [Stripe / none]
- Notifications: [Expo Push Notifications / none]
- AI: [model/API if needed / none]
- Third-party: [list or none]
- Platform: [iOS / Android / Both]

## Core Features (v1)
1. [Feature 1 — brief description]
2. [Feature 2 — brief description]
3. [Feature 3 — brief description]
[...up to 5]

## Database Schema (initial)
[List key tables and their main columns based on the features described]
Example:
- users: id, email, full_name, avatar_url, created_at
- [table]: [columns]

## Screen Map
[List all screens/routes the app needs]
- / (Home / Feed)
- /login
- /register
- /profile/[id]
- [etc.]

## Design Direction
[Summarise the vibe, colour palette, and any references]

## Out of Scope (v1)
[Things explicitly not in v1 — helps Claude Code stay focused]
```

---

### Step 3 — Generate the Claude Code Prompt

After the brief, produce a clearly labelled, ready-to-paste Claude Code prompt.

Format it in a code block the user can copy directly.

The prompt must follow this structure:

````
## Claude Code Prompt — Paste this into your terminal

---

You are building **[App Name]** — [one sentence description].

## Stack
- Expo (React Native) with Expo Router (file-based routing)
- TypeScript (strict mode)
- NativeWind v4 for styling
- Supabase for auth, database (Postgres), and storage
- Vercel Functions for server-side logic
- Zustand for state management
- React Hook Form + Zod for forms and validation
[Add payments, notifications, AI integrations if applicable]

## Project Setup Instructions

1. Scaffold the project:
```
npx create-expo-app@latest [app-name]
cd [app-name]
```

2. Install dependencies:
```
npx expo install react-native-reanimated react-native-worklets react-native-safe-area-context
npm install nativewind@^4
npm install --save-dev tailwindcss@^3.4.17
npx expo install @supabase/supabase-js expo-sqlite
npm install zustand
npm install react-hook-form @hookform/resolvers zod
[add stripe, notifications, AI SDKs as needed]
```

The default Expo template already includes TypeScript and Expo Router. Remove its example screens. NativeWind v4 needs Tailwind CSS v3, not v4. Check the current NativeWind and Expo docs before installing, because versions change.

3. Configure:
- Set up `tailwind.config.js` for NativeWind
- Create `app/_layout.tsx` as root layout with Expo Router
- Create `.env.local` with EXPO_PUBLIC_SUPABASE_URL and EXPO_PUBLIC_SUPABASE_PUBLISHABLE_KEY [and EXPO_PUBLIC_API_URL if needed]
- Anything named EXPO_PUBLIC_ ships inside the app and can be read by anyone. Keep the Supabase secret key, Stripe secret key and AI keys in Vercel only
- Add `.env.local` to `.gitignore`
- Create `lib/supabase.ts` — Supabase client singleton
- Create `store/` directory for Zustand stores

## Database Schema (Supabase)

Create these tables in Supabase with Row Level Security enabled:

[Paste tables from the brief here]

Also create these RLS policies:
- Users can only read/write their own rows
- [any additional policies based on features]

## Folder Structure

```
app/
  _layout.tsx          ← Root layout, auth guard
  (auth)/
    login.tsx
    register.tsx
  (app)/
    index.tsx          ← Home screen
    [other screens]
components/
  ui/                  ← Reusable UI components
  [feature components]
lib/
  supabase.ts
  [other clients]
store/
  [zustand stores]
types/
  index.ts
constants/
  colors.ts
  config.ts
```

## Features to Build

Build each feature fully before moving to the next. For each feature:
- Create the screen(s)
- Wire up Supabase queries (use react-query pattern with Zustand)
- Add form validation with Zod where applicable
- Handle loading and error states
- Test on both iOS and Android layouts

### Feature 1: [Name]
[Description of what to build, including specific UI and data requirements]

### Feature 2: [Name]
[Description]

[Continue for all features]

## Auth Flow

[If auth is required:]
- Implement Supabase Auth with [providers]
- Protect all (app) routes — redirect to /login if no session
- Store session in Zustand
- Handle token refresh automatically
- If you offer Google or another social login on iOS, check whether Apple also requires Sign in with Apple
- Let people delete their account from inside the app

[If no auth:]
- Skip auth entirely

## Design Guidelines
- Style: [vibe from answers]
- Primary colour: [hex or description]
- Use NativeWind utility classes throughout — no StyleSheet.create()
- Dark mode: [yes/no] — use NativeWind's dark: variant
- Fonts: [Expo Google Fonts or system fonts]
- All touchable elements must have proper hitSlop and active opacity

## Vercel Functions (if applicable)
[Only include if the user needs server-side logic:]
- Create `api/` directory at project root
- Each function exports a default handler
- Deploy to Vercel and set environment variables

## Quality Requirements
- TypeScript: no `any` types, all props typed
- All async operations have loading + error states
- Forms use React Hook Form + Zod — no raw controlled inputs
- No hardcoded strings — use constants
- Supabase calls are centralised in `lib/` or custom hooks, not inline in components
- Handle offline/network errors gracefully

## Deliverable
When complete, provide:
1. All source files
2. Setup instructions (env vars needed, Supabase tables to create)
3. Any known limitations or next steps for v2

---
````

---

### Step 4 — Wrap Up

After delivering both the brief and the Claude Code prompt:

1. Tell the user what to do next:
   - Copy the Claude Code prompt
   - Open their terminal and run `claude` (Claude Code CLI)
   - Paste the prompt and hit enter
   - Claude Code will scaffold the entire project

2. Offer to:
   - Refine any part of the brief or prompt
   - Add or remove features
   - Adjust the stack if they want to swap something out
   - Generate a `CLAUDE.md` project file they can drop into the repo for persistent context

---

## Tips for Generating Good Prompts

- **Be specific about screens.** Vague prompts produce vague code. Name every screen.
- **Include the schema.** Claude Code builds better when it knows the data model upfront.
- **Sequence features.** Tell Claude Code to build one feature at a time — it stays focused.
- **Specify error handling.** If you don't ask for it, it often gets skipped.
- **NativeWind not StyleSheet.** Always specify this — Claude defaults to StyleSheet otherwise.
- **RLS on by default.** Always mention Row Level Security so Supabase is set up securely.
