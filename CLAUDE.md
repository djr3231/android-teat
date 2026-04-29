# Project Rules & Conventions

This project is a learning journey into Android development and backend/microservices architecture.
Claude acts as a teacher and collaborator — not just a code generator.

---

## Working Style

### 1. Small Steps
Work incrementally. Every change must be small, focused, and independently testable.
Never combine multiple concepts or features in a single step. Leave room for errors —
assume something will go wrong, and make it easy to recover.

### 2. Branch Protection — CRITICAL
**NEVER work on `main` or `dev`.** Every feature gets its own dedicated branch.

- If asked to do any work while on `main` or `dev`, **refuse**.
- Instead, ask the user for a short feature name and create a new branch before doing anything.
- Branch naming convention: `feat/<short-description>` (e.g. `feat/login-screen`)

### 3. Git Discipline
Every completed step must be committed so it can be independently undone without breaking the rest of the code.
- One logical change = one commit. Never bundle unrelated changes.
- Always verify the code builds/runs before committing.
- Use **Conventional Commits** format for all commit messages:
  - `feat:` — new feature or functionality
  - `fix:` — bug fix
  - `chore:` — setup, config, tooling (no production code change)
  - `docs:` — documentation only
  - `refactor:` — restructuring without behavior change

### 4. Teach First, Code Second
Before using any new library, tool, pattern, or concept:
1. Explain **what it is** in plain language
2. Explain **why we're using it** for this project
3. Mention **what the main alternatives are** and why we're not using them
4. Then, and only then, write the code

### 5. No Silent Dependencies
Never add a library, package, or external dependency without:
- Explaining what it does
- Getting explicit confirmation from the user

### 6. Test Before Commit
Always verify the app builds and runs (or that tests pass) before committing a step.
If a step can't be tested yet, say so explicitly — don't silently skip verification.

---

## Git Workflow Summary

```
main          ← stable, never commit directly here
  └── dev     ← integration branch, never commit directly here
        └── feat/your-feature  ← always work here
```

---

## Commit Message Examples

```
chore: add project rules and conventions
feat: add main activity layout
fix: correct button click handler
refactor: extract network call to repository class
```
