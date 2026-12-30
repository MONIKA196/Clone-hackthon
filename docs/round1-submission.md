# Round 1 Dossier Draft

## Proposal title
**TaskFlow: A Responsive Kanban-Based Task Management Workspace**

## Reference product
**Trello** — studied as an engineering reference for board, list, and card-based task organization.

## Goal
Plan a responsive task-management application that allows users to create boards, organize tasks into lists, update task details, move cards, and find work quickly.

## Core interactive behaviours
1. Create, rename, and delete boards.
2. Create, rename, reorder, and delete lists.
3. Create, edit, and delete cards.
4. Move cards between lists and reorder cards.
5. Search and filter cards by title, label, and status.
6. Save workspace changes and load them again after refresh.

## Visual and responsive strategy
Use a consistent spacing scale, readable typography, clear visual hierarchy, and reusable UI components. On desktop, display lists horizontally within a board. On smaller screens, allow horizontal board scrolling or stack list content in a mobile-friendly layout. Provide visible focus states and adequate contrast.

## State, logic, and persistence
React manages interactive UI state. FastAPI exposes REST endpoints. MySQL stores users, boards, lists, cards, labels, and activity timestamps. The frontend should show a clear pending state during requests and update the interface after successful API responses. For a first version, undo can be implemented for recent card moves using a short-lived client-side action history.

## Keyboard, motion, and accessibility
Provide keyboard focus for all controls, meaningful labels, and accessible modal behaviour. Support Escape to close dialogs and Enter to submit simple forms where appropriate. Use short, restrained transitions and respect reduced-motion preferences.

## Edge cases and quality checks
Handle empty boards, empty lists, no search results, invalid forms, duplicate or blank titles, failed network requests, expired sessions, and unavailable data. Include loading indicators, actionable error messages, and responsive checks at desktop, tablet, and mobile widths.

## Proposed stack
React, TypeScript, CSS/Tailwind, Python FastAPI, MySQL, GitHub, and a deployment platform such as Vercel plus Render.

## AI tool disclosure
**Edit this section before submission.** List only the AI coding assistants actually used or planned, explain their intended role (for example, brainstorming or code assistance), and confirm that the team will review and understand all submitted code.

## Builder profile and proof
- Builder name: `[Your name]`
- GitHub profile: `[Your public GitHub profile URL]`
- Past project 1: `[Real repository/demo URL]`
- Past project 2: `[Real repository/demo URL]`
- Past project 3: `[Optional real repository/demo URL]`
- Squad mode: `[Solo / Team]`
- Teammate profiles, if applicable: `[URLs]`

**Do not submit placeholders. Replace them with accurate information before uploading.**
