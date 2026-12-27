---
name: snaga-create-page
description: Create or change a page of this site, a section of it, a template or a translation, in the format of the visual editor of CMS by Snaga. Use for every task about what stands on a page.
---

# Create or change a page

This is all you need for a usual page. The YAML of a page is long, so:

- **Never** open files with an `editor` whole and never write their YAML by hand. `pnpm cms page` shows and takes the same elements in a short form.
- Do not read the documents of the CMS or the components first. Open one when something here is not enough: `node_modules/@snaga/cms/docs/compositions.md`.
- Do not write scripts that generate pages or take screenshots.

## Steps

1. `pnpm cms page kit`: classes with their CSS, components with their fields, variables, pictures. Once per session.
2. `pnpm cms page outline home 1`, then `pnpm cms page show home <id>` for **one** section close to what you need. For a new page also `pnpm cms page outline templates/page`: what the template shows by itself, such as the title.
3. Write all sections in the short form into one file outside of the repository, and `put` them, or `new` for a new page. Not one by one.
4. Look at it: `pnpm cms shot /pricing`. For details `--part 2`, the second section. Repair everything you see in one go, and look again only at what changed. Check `--widths 800` and `--scheme dark` once at the end.
5. `pnpm check` and `pnpm build` only if you changed code.

## Commands

```sh
pnpm cms page outline <page> [id] [depth]      # ids, components, classes, texts
pnpm cms page show <page> <id>...              # elements in the short form
pnpm cms page put <page> <file>                # at the end of the page
pnpm cms page put <page> <file> replace <id>   # also: before, after, into
pnpm cms page remove <page> <id>...
pnpm cms page new <page> <file>                # --parent <key> puts it under another page
```

`<page>` is `home`, `home.de`, `blog/first-post`, `templates/page` or `sections/cta`. A file with mistakes changes nothing.

To change an element, `show` it right before, edit that text and `put … replace`. Leave its ids and the line `# seen`: with it the CMS notices that a person has changed the element since. Never put a whole page again.

## Draft or live

- Without an option the commands write a **draft**. The site does not show it: a person looks at it in `/admin` and publishes it.
- `--live` publishes at once. Use it only when the person asked for it, or agreed to it for this work. `pnpm cms shot /address` shows only what is live.
- To take pictures of a draft, ask the person for a link to it from Share in the admin: `pnpm cms shot "<link>"`.
- When there is a draft already, the command stops. If you wrote it in this session, go on with `--draft`. Otherwise ask.

## The short form

The component is the first key. Its value is the main text, or the list of what is inside.

```yaml
- section:
    - heading: One price for everybody
      level: 2
      class: title_section
    - paragraph: Text of the section.
      class: lead
      css: "max-width: 40ch | mobile: max-width: none"
    - row:
        - button: Read more
          to: pages/docs
          variant: primary
          class: button_main
      name: Buttons
      class: actions
  id: pricing
  name: Pricing
  class: section
```

- `id` is made for you. Give one to each section only. Ids never change.
- `name` is what people see in the layers: give it to every container.
- `class`: names from `kit`, with spaces. `css`: only what is special to this element.
- `css` is `property: value; …`, then `| tablet: …`, `| mobile: …`, `| hover: …`, `| mobile hover: …`. Tablet is up to 1023 px, mobile up to 767 px. `padding`, `margin`, `inset`, `gap`, `overflow`, `border` and `border-radius` are written out for you, other properties have their long names.
- `$gap` is `var(--snaga-gap)`. A variable is the whole value of a property: no `calc()` and no gradient with it.
- `to`: an entry such as `pages/about`, or `/path`, `#part`, `https://…`. Prefer the entry: the link follows its address.
- A picture is `image: <id from kit>` with `alt`. If there is no fitting one, leave it out and say so. Do not invent ids.
- Other slots: `slots: { badge: […] }`. When the first key has a text, what is inside stands in `in: […]`.
- Another part of a component than its root: `css: { root: "…", label: "…" }`, the same for `class`.

## A new page

The file has the fields of the page and its elements. The key in the command is the name of the file and never changes.

```yaml
title: Pricing
slug: pricing
meta_title: Pricing
meta_description: One or two sentences for search engines.
editor:
  - section: […]
```

`new` also puts it into the tree of pages. Which other fields there are: `pnpm cms fields pages`. A link in the menu is in `navigation/primary`.

A translation keeps the elements of the original and says only its own texts, by their ids: `pnpm cms page new pricing.de <file>` with

```yaml
title: Preise
editor:
  by-element:
    pricing-heading: { props: { text: Ein Preis für alle } }
```

## Rules

- A page is made of built-in elements and shared classes, so that a person can change each part in the visual editor. No component that is a whole section, no texts in Svelte.
- A new component only for behavior or a shape that elements do not have: small, for any page, with other elements in its slots. See `snaga-create-component`.
- A look that repeats is a class in `styles/classes`, with long names of properties. Sizes and colors that repeat are variables of the theme.
- One `h1` on a page, headings in order.

Report the address, whether it is live or a draft, and what a person still has to do: pictures, texts, publishing.
