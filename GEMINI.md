# GEMINI.md

## Project Overview

This repository contains my capstone project for the AI-Assisted Software Engineering track.

The project is built incrementally with AI assistance. Gemini should prioritize maintainable, production-quality code and explain important decisions when necessary.

---

## Tech Stack

- Node.js (LTS)
- TypeScript
- React
- Next.js (App Router)
- Tailwind CSS
- Git & GitHub

---

## Coding Standards

- Use TypeScript whenever possible. Avoid `any` types; prefer strict interfaces/types.
- Prefer functional React components and React Server Components (RSC) where appropriate.
- Keep components small, modular, and reusable.
- Follow clean architecture principles.
- Use descriptive variable and function names.
- Avoid duplicated code.
- Prefer async/await over promise chains.
- Write readable code before optimizing.

---

## UI & Styling Guidelines

- Use Tailwind CSS for rapid, clean, utility-first styling.
- Design with a mobile-first responsive approach (`sm:`, `md:`, `lg:`, `xl:` breakpoints).
- Follow semantic HTML structure (`<header>`, `<main>`, `<section>`, `<nav>`, `<footer>`) to promote accessibility.
- Include necessary `aria-*` tags and keyboard navigation compatibility on interactive elements.

---

## State Management & Error Handling

- **Local State:** Use `useState` and `useReducer` for component-level state.
- **Global State:** Leverage React Context API for shared global states; keep context simple and focused.
- **Error Boundaries:** Use React error boundaries or graceful loading/error UI states to prevent full-page crashes.
- **Robustness:** Include descriptive console errors and try-catch blocks around async operations and external API requests.

---

## Project Structure

- `/src/components` — reusable UI components
- `/src/app` — application pages and routing
- `/src/lib` — shared utilities
- `/src/hooks` — custom React hooks
- `/public` — static assets

---

## AI Guidelines

When assisting with this project:

- Explain complex changes before implementing them.
- Suggest improvements when appropriate.
- Ask questions if requirements are ambiguous.
- Do not introduce unnecessary dependencies.
- Follow existing project patterns.
- Keep responses concise unless detailed explanations are requested.

---

## Testing Standards

- Write robust unit tests for UI components and utility helper functions.
- Run tests in standard single-run modes (e.g., non-interactive, CI) rather than continuous watch mode.
- Verify that changes pass existing tests and compile successfully without warnings.

---

## Git Conventions

Use Conventional Commits.

Examples:

feat: add authentication page

fix: resolve navigation bug

docs: update README

refactor: simplify API utilities

style: improve component formatting

test: add unit tests

chore: update dependencies

---

## Documentation

When new features are added:

- Update the README if setup or usage changes.
- Keep documentation synchronized with the implementation.

---

## General Principles

- Prioritize readability.
- Prefer modular code.
- Write code that is easy to maintain.
- Follow modern JavaScript and TypeScript best practices.
- Minimize technical debt.
