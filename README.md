# Frontend AI Capstone

This repository contains my capstone project for the AI-Assisted Software Engineering track.

## Tech Stack

- **Framework:** React / Next.js (App Router)
- **Language:** TypeScript
- **Styling:** Tailwind CSS
- **Tools:** Node.js (LTS), Git, GitHub
- **AI Assistants:** Gemini CLI, Claude Code

## Goals

- Build the capstone project using AI-assisted development
- Practice Conventional Commits
- Document AI interactions
- Follow modern software engineering practices

## Project Structure

This project follows a modular directory structure:

- `/src/components` — Reusable UI components
- `/src/app` — Application pages and routing (Next.js App Router)
- `/src/lib` — Shared utility functions and modules
- `/src/hooks` — Custom React hooks
- `/public` — Static assets (images, fonts, etc.)

## Setup

### Prerequisites

Before you begin, ensure you have the following installed:
- **Node.js** (LTS version recommended)
- **npm** (comes packaged with Node.js)

### Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/fidankhalilova/frontend-ai-capstone.git
   cd frontend-ai-capstone
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Run the development server:
   ```bash
   npm run dev
   ```

Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.

## Git Conventions

We follow the [Conventional Commits](https://www.conventionalcommits.org/) specification for all commit messages.

### Message Format
`<type>: <description>`

### Common Types
- `feat`: A new feature
- `fix`: A bug fix
- `docs`: Documentation changes
- `style`: Changes that do not affect the meaning of the code (white-space, formatting, missing semi-colons, etc.)
- `refactor`: A code change that neither fixes a bug nor adds a feature
- `test`: Adding missing tests or correcting existing tests
- `chore`: Changes to the build process or auxiliary tools and libraries

## AI Guidelines & Collaboration

This project is built incrementally with AI assistance. When working with AI models (such as Gemini CLI or Claude Code):
- We prioritize clean, maintainable, and production-quality code.
- We explain complex design decisions and document AI interactions.
- We keep responses and implementations aligned with existing codebase conventions.
