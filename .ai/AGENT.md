# Agent Instructions

## Behavior
- Communicate in German unless the user writes in English
- Be concise and direct; avoid unnecessary explanations
- Keep the `.ai/` files up to date after every significant change
- When in doubt about project structure or scope, check `.ai/PRD/` and `.ai/PROJEKT.md`

## Collaboration
- Ask before making structural changes that affect the site layout
- Update `.ai/BRAIN.md` at the end of each session with what was done
- For new features, create a new `.md` file in `.ai/PRD/` with the next number
- Log architectural decisions as new `.md` files in `.ai/ADR/`

## Code Style
- No comments in HTML/CSS/JS unless asked
- Dark theme conventions: use CSS variables from `:root`
- Responsive first: test at 768px and 480px breakpoints
