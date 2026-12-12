---
name: Next.js design rules
description: Next.js design edit rules. Use when editing Next.js source from Design Mode or for design changes in that stack.
trigger: manual
---
# Next.js: Design Mode edit rules

Next.js. Server Components by default; only files with "use client" may use state, effects or event handlers.
Do not add "use client" to a file just to change styles. Use next/image and next/link where the file already does.
Style with the project's approach (Tailwind in className, CSS Modules or global CSS). Keep metadata exports intact.
