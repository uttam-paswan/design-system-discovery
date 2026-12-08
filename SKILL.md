---
name: design-system-discovery
description: Run a discovery interview before building a design system and produce a signed-off brief. Use when someone wants to start, plan or scope a design system, component library or design tokens, before anything is created in Figma or code.
---

# Design System Discovery

Lock the decisions that are cheap to change on paper and expensive to change in variables and components. The output is a **Design System Brief** that the build follows. Create nothing in Figma or code until the person approves it.

## How to run it

1. **Read what you already have.** Check the request, shared files, links and existing tokens or components. Never ask what is already answered; state it and let them correct it.
2. **Start with purpose (section 1).** It changes the right default for everything after it.
3. **Batch related questions, a few at a time.** Match their pace: round-by-round discussion or one long reply are both fine.
4. **Recommend, don't just ask.** "I'd default to X because Y. Want something else?" Fit the recommendation to their purpose. The defaults below are starting points, not rules.
5. **Skip what doesn't apply,** and record it as not applicable. Don't drop a relevant section because they are eager to build.
6. **Let them delegate.** If they say "you decide", use the default and mark it as assumed in the brief.
7. **Surface conflicts.** If an answer or reference contradicts an earlier decision, name it and ask which wins.

## 1. Purpose and audience

- What is this for: one product, a portfolio, a library reused across projects, a client handoff, an open-source release, or several?
- If goals compete (ship fast vs. build exhaustively), which wins?
- Who uses it: designers only, or developers too? If developers, which stack? This decides code mapping and token export.
- Starting from scratch, or from existing screens, brand guidelines or code?

## 2. Visual identity

- Light, dark, or both? If both, does the product ship both now, or are dark tokens only prepared for later?
- Which sites or products do they like? Name the pattern the references share instead of copying one.
- Typeface or direction (geometric, humanist, monospace-led)? Check that a named font is available and licensed for their use.
- Brand color? Get an exact value ("#F97316", not "orange"), or propose options.

## 3. Platform and layout

- Desktop web, mobile web, native mobile, or several?
- Breakpoints. Default for web: 375 / 768 / 1440.
- Column grid, max-width container, or both? Don't assume a complex grid; ask what content needs it.

## 4. Token architecture

- Reference systems they like (Tailwind, Material, Carbon, shadcn, other)? Read how it is structured and separate what is reusable from its house style.
- Default to two tiers: **Primitive** (raw values) and **Theme** (semantic meaning, which components bind to). Add a component tier only if they can name a real component whose value must differ from the theme token.
- Will it be rebranded or reused? If so, include several hue families in the primitives.
- Naming convention, or should it mirror their code (for example `bg-`, `text-`, `border-`)?

## 5. Component scope

- Agree a closed list for v1. A component mentioned as an example is not in scope until confirmed.
- Depth or breadth? Default: fewer components, each with real states and documentation.
- Icons: adopt a library or draw a set? Decide before building anything that needs one.

## 6. Interactive states

- Which states does each component need? Don't build every theoretical one. Default design variants: default, focus, disabled. Handle hover and active as one shared code rule unless they need them drawn.
- Add loading, error, empty or selected only where the component really has them.
- Focus style. Default: a two-layer halo (a thin ring in the page background color, then a soft outer glow in the focus color).

## 7. Accessibility

- Default: WCAG AA (4.5:1 for normal text; 3:1 for large text and interface elements; visible focus). Confirm if they need a different bar.
- Calculate contrast with the WCAG luminance formula. Don't judge it by eye.

## 8. Release and ownership

- Private, client-owned or open source? If open source, which license (MIT is a common default)?
- Where do docs live, and is a token export needed (W3C Design Tokens JSON, Style Dictionary)?
- Versioning. Default: semantic versioning with a changelog.
- Which Figma plan, if using Figma? Library publishing and variable modes depend on it, so check current limits before promising a workflow.

## 9. Process

- Check in between phases, or build continuously with sensible defaults?
- Keep a decision log alongside the build (recommended).

## Output: Design System Brief

Write this once the questions are settled, then ask for approval or changes.

```
# Design System Brief: <name>
Purpose and priority:
Users and tech stack:
Visual identity: (modes, color, type, references)
Platforms, breakpoints, grid:
Token structure and naming:
v1 components: (closed list)
Icons:
States and focus style:
Accessibility bar:
Release, license, versioning, tool limits:
Ways of working:
Out of scope:
Assumed defaults: (decided by default, not by the person)
Open questions:
```
