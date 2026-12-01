# Alma Structure

This document defines the shared design and implementation principles for the Alma Structure website.

Follow these principles regardless of the coding agent or tool being used.

The website should remain quiet, plain, and structurally clear.

Do not redesign or embellish it into a conventional portfolio, creative studio, startup, or product website.

---

## Design Principles

The visual direction is based on plain text, typography, and whitespace.

- Use a simple single-column layout.
- Keep everything left-aligned.
- Use typography and whitespace to communicate structure.
- Avoid decorative UI.
- Do not use cards.
- Do not use shadows.
- Do not use gradients.
- Do not use decorative backgrounds.
- Avoid borders and separators unless they are genuinely necessary.
- Do not create a hero section.
- Do not introduce large display typography.
- Do not add illustrations, icons, badges, or decorative graphics unless explicitly requested.
- Do not add animations or scroll effects unless explicitly requested.
- Do not add conventional portfolio-site decoration simply to make the page appear more designed.

The page should feel intentionally plain rather than unfinished.

---

## Typography

Use a quiet, neutral monospace-oriented system font stack.

Avoid relying on external web fonts unless explicitly requested.

Use `18px` as the default and primary font size.

Typography should remain nearly uniform across:

- site name
- section headings
- work numbers
- work titles
- descriptions
- metadata
- links
- footer text

Headings may use the same `18px` font size as normal text.

Do not create hierarchy through large differences in font size.

Avoid responsive display typography and large `clamp()`-based font scaling.

Communicate hierarchy primarily through:

- whitespace
- position
- grouping
- line breaks
- casing

Use a comfortable but restrained line-height.

Letter spacing should remain natural and understated.

---

## Spacing

Whitespace is the primary visual design element of the site.

Use spacing to make the information structure understandable without relying on boxes, colors, or large typography.

Use an approximate spacing rhythm based on multiples of `8px`.

As a general guide:

- Closely related elements: `8–16px`
- Small groups: `24–32px`
- Information blocks: `48–64px`
- Major sections: `96–128px`

These values are guidelines, not rigid rules.

Large areas of whitespace are intentional.

Do not automatically reduce large gaps simply because they appear unusually spacious.

In particular, major transitions such as:

- site name → Works
- Works → first work
- end of Works → footer

may use substantial whitespace.

The structure should be understandable from spacing alone.

---

## Layout

Use a single-column, left-aligned layout.

The main content area should use approximately:

`max-width: 800px`

Do not center the content like a conventional article or portfolio container.

The content should remain visually anchored to the left side of the viewport.

Use simple and consistent horizontal page padding.

Desktop page padding may be approximately `24–32px`.

On smaller screens, reduce horizontal padding as necessary while preserving the same structure and visual character.

Do not significantly redesign the layout between desktop and mobile.

Responsive behavior should mainly consist of:

- adapting available width
- reducing horizontal padding
- allowing text to wrap naturally

The visual hierarchy should remain essentially unchanged across viewport sizes.

---

## Colors

Use a restrained neutral palette.

### Background

`#F4F5F5`

A near-white neutral gray.

Do not replace it with pure white unless explicitly requested.

### Primary text

`#202426`

### Secondary text

`#747B7D`

Use secondary text sparingly.

### Hairline

`#DDE1E1`

Use only if a separator is genuinely necessary.

Prefer whitespace instead.

### Alma cyan

`#58B9C8`

This color is reserved primarily for future Alma Structure branding, logo, or symbol use.

Do not treat Alma cyan as a generic UI accent color.

Do not automatically apply it to:

- links
- headings
- hover states
- work numbers
- decorative elements

The site should work visually without using Alma cyan at all.

---

## Links

Keep links visually simple.

External links may use the `↗` character.

Example:

`note ↗`

`GitHub ↗`

Do not turn text links into buttons.

Avoid pills, backgrounds, borders, icons, or other button-like treatments.

Hover and focus states should remain subtle.

Acceptable treatments include:

- underline
- small opacity change
- similarly restrained text-only feedback

Keyboard focus must remain clearly visible.

---

## Works

Works should be designed as a repeatable semantic structure.

Each work may contain:

1. Work number
2. Work title
3. Short description
4. Type and year
5. Related links

Example:

01

SUPER NORMAL JUDGE

A super-normal modification checker.

Web Application · 2026

judge.almastructure.com ↗  
note ↗  
GitHub ↗

### Related links

List related links in this order:

1. The work itself, labeled with its domain name
2. note
3. GitHub

Include only links that are published.

Do not add placeholder links or non-clickable link text for unpublished destinations.

Future works such as `02`, `03`, and later entries should be addable without redesigning the page.

Do not wrap individual works in visually distinct cards or panels.

Separate works primarily through whitespace.

---

## Footer

Keep the footer minimal.

Current content:

`© 2026 Alma Structure`

When the page contains little content, the footer should naturally sit near the bottom of the viewport.

Prefer normal document flow using layout techniques such as flexbox and `min-height`.

Do not use unnecessary absolute or fixed positioning.

As more works are added, the footer should naturally move downward with the content.

---

## Brand Name

When `Alma Structure` is used as a brand name, add `™` preceded by a thin space (U+2009).

`Alma Structure&thinsp;™`

In HTML, write the thin space as `&thinsp;` so it stays visible in the source.

This applies to places such as:

- the page `<title>`
- the site name in the header

Do not add `™` in:

- descriptive text, such as the meta description
- the copyright notice (`© 2026 Alma Structure`)

---

## Files

Place all files served by the website in `public/`.

`public/` is the deployed directory. Anything placed there becomes publicly accessible.

Keep repository files that are not part of the website, such as `AGENTS.md` and `.gitignore`, outside `public/`.

Pushing to `main` deploys `public/` to production at `https://almastructure.com`.

Do not push to `main` unless the change is intended to go live.

---

## Commits

Use `Alma Structure` as the author and committer name for all commits.

Use `hello@almastructure.com` as the author and committer email for all commits.

Do not add `Co-Authored-By` trailers to commit messages.

Do not add AI attribution, such as "Generated with …", to commit messages or pull request descriptions.

This keeps the authorship of the work unified under Alma Structure. It is not intended to hide the use of AI tools.

---

## HTML

Use semantic HTML.

Prefer appropriate elements such as:

- `header`
- `main`
- `section`
- `article`
- `footer`
- headings
- paragraphs
- links

Keep the document structure simple and understandable.

The site is currently a single page, so the site name in the header is the `h1`.

Section headings, such as Works, are `h2`, and work titles are `h3`.

Revisit this heading structure when the site expands to multiple pages.

Do not add unnecessary wrapper elements solely for styling convenience.

Accessibility and correct document semantics take priority over reproducing superficial visual details.

---

## CSS

Keep CSS simple and maintainable.

Prefer straightforward CSS over abstractions that provide little value for a site of this size.

Use CSS custom properties for shared values such as:

- colors
- typography
- spacing
- content width

Avoid introducing a CSS framework unless explicitly requested.

Avoid unnecessary utility systems or component abstractions.

The CSS should make the design principles visible and easy to adjust.

---

## JavaScript

Do not use JavaScript unless functionality genuinely requires it.

The current site should be implementable with HTML and CSS alone.

Do not add JavaScript for:

- visual effects
- animation
- navigation effects
- hover behavior
- layout behavior that CSS can handle

---

## Responsive Design

Keep responsive behavior minimal.

Do not create separate desktop and mobile visual systems.

The site should feel like the same document viewed through a narrower window.

Preserve:

- typography
- hierarchy
- ordering
- spacing relationships
- overall visual character

Adjust only what is necessary for readability and available width.

---

## General Implementation Rule

When uncertain, choose the simpler solution.

Do not add elements, styles, interactions, abstractions, or dependencies unless they solve an actual problem.

Do not interpret simplicity as an invitation to add conventional design polish.

Whitespace is intentional.

Uniform typography is intentional.

The lack of decoration is intentional.

The website should remain quiet enough that the Works themselves gradually define what Alma Structure is.