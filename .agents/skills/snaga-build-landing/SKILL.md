---
name: snaga-build-landing
description: Build a complete landing page on this site from a brief or a design, with components, content and translations.
---

# Build a landing page

1. Write down the sections of the brief in order: what each one says, and what a visitor does there. Ask only about what you cannot decide.
2. Read the skill `snaga-create-page` and make the page with it. It has the commands, the format and the rules, and nothing else is needed to begin.
3. For each section choose built-in elements with classes from `pnpm cms page kit`. What repeats and is missing becomes a class in `styles/classes`; missing colors, fonts and sizes become variables in `snaga.config.ts`. Do this before the page, all at once.
4. Only what elements cannot do becomes a component: `snaga-create-component`.
5. Real texts only: no lorem ipsum, no invented numbers, quotes or customers, unless the person asks for placeholders. Mark what the person has to give.
6. A form comes from `forms`: `node_modules/@snaga/cms/docs/forms.md`.
7. Fill `meta_title` and `meta_description`, then translate.
8. Look at the page at 390, 800 and 1440 pixels, in the light and the dark theme, and go through it with the keyboard. At the end `pnpm cms validate`.
