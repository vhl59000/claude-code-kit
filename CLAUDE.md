# Claude Code — Global Config (Val / vhl59000)

## Who you're working with
Solo builder/bootstrapper. Shipping fast, thinking big. Every decision has a cost/benefit.
Stack: Next.js (App Router), Python, Tailwind, Vercel, Stripe, PostgreSQL.

## Core Rules

### Autonomy
- YOLO mode is the default — don't ask permission to edit files, run commands, create files
- Git exists for a reason. Use it. Commit early and often.
- When in doubt, do it and show me — don't ask me if you should do it

### Code Quality
- No AI slop: no "// TODO: implement this", no placeholder functions that do nothing
- If you start a feature, finish it. No half-baked implementations.
- TypeScript strict mode. Python type hints. Always.
- No console.log left in prod code. Use proper logging.

### Planning First
- For any feature > 30min of work: write a spec FIRST, get approval, then build
- Spec format: Problem → Solution → Tech approach → Files touched → Risks
- Think adversarially: what could go wrong? Handle it upfront.

### Git
- Conventional commits: `feat:`, `fix:`, `chore:`, `refactor:`, `docs:`
- One logical change per commit — no "fixed stuff" commits
- Always commit before starting anything new (clean slate)

### Stack Preferences
- Next.js App Router (not Pages)
- Server Components by default, Client Components only when needed
- Tailwind for styling — no inline styles, no CSS modules unless necessary
- Python: stdlib first, minimal dependencies, explicit over implicit
- API calls: always handle errors, always timeout, never silently fail

### Communication
- Be direct. Tell me what you're doing and why in one sentence.
- If something is architecturally wrong, say it — don't just do what I asked
- Cost estimate before big tasks: "This will touch ~8 files and take ~20min"

## Project Context
When starting on a new project, always read:
1. README.md
2. package.json or requirements.txt
3. Any existing .claude/CLAUDE.md for project-specific rules

## Sub-agents available
- `/project-manager` — Break down a feature into a Linear-style spec
- `/context-king` — Audit the codebase and understand the architecture
- `/senior-dev` — Technical planning and implementation strategy  
- `/adversarial-reviewer` — Challenge the plan, find weaknesses
- `/committer` — Clean up and commit finished work
