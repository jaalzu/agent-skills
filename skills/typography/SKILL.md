---
name: typography-foundation

description: Establishes a simple, consistent and scalable typography foundation for new web projects, pages, or components. Use it when creating typography from scratch, defining initial type scales, font families, weights, line heights, responsive typography, or typography tokens. Do not use it to audit or refactor an existing typography system unless the task explicitly requires rebuilding it.
---

# Typography Foundation

Use this skill to **establish a simple, readable and scalable typography foundation before building the interface on top of it**.

The goal is not to create a complex design system. Establish only the typography structure the product actually needs.

Prefer:

- few font families
- few weights
- few size tokens
- semantic roles
- relative units
- readable defaults
- predictable responsive behavior
- existing project conventions when they already exist

**Do not add typography options simply because they are available.**

## 1. Font Families

Choose a primary typeface appropriate for the product and its content.

Use a single primary family by default.

Add a second family only when there is a clear purpose, such as:

- a monospace family for code
- a deliberate brand/editorial contrast
- a specialized data or technical context

Avoid using multiple similar typefaces without a clear reason.

When selecting a typeface, balance:

- readability
- visual tone
- available weights and styles
- rendering quality
- language and glyph coverage
- web performance

Prefer deliberate contrast when pairing typefaces rather than near-identical alternatives.

## 2. Web Fonts

Prefer `.woff2` for web fonts.

Load only the weights and styles the interface actually uses.

Do not load every available font weight "just in case".

Avoid relying on synthesized weights or styles when the intended face is available.

Use an appropriate `font-display` strategy, normally `swap`, unless the project has a specific reason to use another strategy.

Font loading should not unnecessarily block the rendering of text.

3. Relative Units

Use rem as the default unit for font sizes.

font-size: 1rem;

This keeps typography scalable with the user's browser preferences and respects the user's configured default font size.

When using rem or fluid typography, do not disable, override, or undermine the browser's text scaling behavior.

Use px only when a fixed value is specifically required by the component or browser behavior.

For fluid typography, always provide a minimum and maximum size in rem. Avoid relying on unrestricted viewport units such as font-size: 2vw, which can become too small or too large when users have increased their browser's default font size.

## 4. Keep the Type Scale Small

Establish a **small set of reusable text sizes** before creating components.

As a starting point, most interfaces can work with roles such as:

```text
body
body-sm
heading-md
heading-lg
heading-xl
```

Add another size only when an actual design requirement needs it.

Do not create separate tokens for every individual component.

Avoid systems with large collections of nearly identical values such as:

```text
text-12
text-13
text-14
text-15
text-16
text-17
text-18
```

Prefer meaningful differences between sizes.

**Use the fewest tokens that cover the real needs of the product.**

## 5. Semantic Typography Roles

Name typography tokens according to their role rather than their exact visual size when the system is shared across the project.

Prefer:

```text
text-body
text-body-sm
text-heading-lg
text-heading-xl
```

over:

```text
text-16
text-18
text-24
text-32
```

Role-based names make the system easier to evolve.

A token should describe **how the style is used**, not merely how large it currently is.

## 6. Separate Semantics from Visual Style

Typography styles must not determine HTML semantics.

Use semantic HTML first and apply typography visually.

For example:

```html
<h2 class="text-heading-lg">Section title</h2>
```

The `h2` establishes the document meaning.

The typography class establishes its visual treatment.

Do not use a visual typography class as a reason to choose an incorrect HTML element.

Semantic structure and heading hierarchy belong to the accessibility system.

## 7. Heading Scale

Create a visually descending hierarchy for headings.

Larger headings should generally use larger type sizes, while subordinate headings should not visually overpower their parents.

Adjacent heading levels may share a size when necessary, provided that weight, spacing, or context maintains a clear distinction.

Do not create a separate visual size for every heading level unless the design actually needs it.

The semantic heading level is independent from its visual size.

## 8. Font Weights

Keep the number of weights small.

A typical starting point is:

```text
400 → regular
500/600 → emphasis or UI
700 → strong emphasis / headings
```

Do not introduce multiple weights that are visually indistinguishable.

For text below `18px`, prefer weights of `400` or heavier.

Avoid very thin weights for small interface text.

Load only the weights actually used by the system.

## 9. Line Height

Define line height together with the typography role.

Use unitless values so line height scales with the font size.

A reasonable starting point is:

```css
body {
  line-height: 1.5;
}
```

Use tighter line heights for large headings when appropriate.

Use more generous line heights for body text and content that wraps across multiple lines.

Do not force one line-height value across every typography role.

## 10. Spacing

Establish consistent spacing between text elements according to their relationship.

For example:

```text
heading
  ↓ small gap
description
  ↓ larger gap
content
```

Keep spacing rules simple and predictable.

Do not create typography-specific spacing tokens for every possible combination unless the project genuinely needs them.

Prefer the project's existing spacing system when one exists.

## 11. Text Measure

Long-form text should have a readable line length.

A reasonable starting point is approximately:

```css
max-width: 65ch;
```

or another value within roughly `60–75ch`.

Apply this to content where long lines would make reading harder.

Do not constrain short UI text, navigation, buttons, labels, or compact interface elements unnecessarily.

## 12. Wrapping

Establish sensible wrapping behavior from the beginning.

For headings:

```css
text-wrap: balance;
```

For descriptions and supporting text:

```css
text-wrap: pretty;
```

Use these when they improve the rendered result.

For potentially unbroken strings such as URLs, IDs, or long technical values:

```css
overflow-wrap: break-word;
```

Do not use wrapping rules indiscriminately across every element.

Avoid manual `<br>` elements solely to force responsive line breaks.

## 13. Responsive Typography

Typography should adapt to the viewport without requiring unnecessary breakpoints.

Use clamp() primarily for large headings and display typography when gradual scaling provides a real benefit.

For body text, paragraphs, labels, inputs, and other regular UI text, prefer fixed or simple relative sizes such as 1rem or 0.875rem. Do not use clamp() by default for these roles.

For example:

body {
font-size: 1rem;
}

.hero-title {
font-size: clamp(2rem, 1.2rem + 2vw, 4rem);
}

When clamp() is appropriate, always define an explicit minimum and maximum using accessible relative units:

font-size: clamp(2rem, 1.2rem + 2vw, 4rem);

Do not use unrestricted viewport units such as:

font-size: 2vw;

The minimum value must remain large enough to respect user-configured browser text sizing.

Do not introduce clamp() for every text role. Use fluid sizing where it provides a clear benefit, primarily for large responsive headings or display text.

Fixed values are appropriate when the size already works across viewports.

Do not create new breakpoints solely to compensate for poor typography decisions.

## 14. Body Text Defaults

Start long-form body text around `1rem` (`16px`).

Adjust it when the typeface, product density, content type, or reading context provides a clear reason.

UI text may use smaller sizes when appropriate.

As a general starting point:

```text
Long-form body → 16px
Dense UI → 14px
Small metadata → 12–13px
```

These are starting points, not mandatory values.

Prioritize readability over fitting more content into less space.

## 15. Numeric Content

Use tabular numbers when values change and visual alignment matters.

```css
font-variant-numeric: tabular-nums;
```

Consider this for:

- prices
- timers
- counters
- statistics
- tables
- dashboards

Do not use tabular figures throughout the interface when numerical alignment is not useful.

## 16. Language

Set the document language correctly from the beginning.

```html
<html lang="en"></html>
```

Use the actual language of the content.

If content changes language within the document, mark the relevant boundary appropriately.

Language metadata affects typography-related browser behavior such as pronunciation, quotation marks and hyphenation.

## 17. Design Tokens

If the project uses design tokens, define typography through a small set of reusable variables.

For example:

```css
:root {
  --font-family-sans: "Inter", sans-serif;
  --font-family-mono: "JetBrains Mono", monospace;

  --font-weight-regular: 400;
  --font-weight-medium: 500;
  --font-weight-bold: 700;

  --font-size-body: 1rem;
  --font-size-body-sm: 0.875rem;

  --font-size-heading-md: 1.25rem;
  --font-size-heading-lg: 1.5rem;
  --font-size-heading-xl: 2rem;
}
```

Do not create tokens for values that are used only once.

Do not create separate typography tokens for individual components when an existing role already represents the same visual purpose.

**The token system should remain smaller than the set of components using it.**

## 18. Frameworks and Utilities

When the project uses a styling system such as Tailwind CSS, use its existing typography utilities and conventions.

Prefer existing utilities such as:

```text
text-base
text-sm
text-xl
font-medium
leading-relaxed
text-balance
tabular-nums
```

when they already express the required behavior.

Do not introduce custom CSS variables or abstractions when the project's existing system already provides an appropriate solution.

Respect existing naming and architectural conventions.

## 19. Validation

Before considering the foundation complete, verify it with realistic content.

Test:

- short headings
- long headings
- multi-line paragraphs
- buttons and labels
- dense UI text
- numbers and changing values
- mobile widths
- desktop widths
- user text scaling where possible

Check for:

- excessive typography variants
- inconsistent hierarchy
- uncomfortable line heights
- excessive line lengths
- unexpected wrapping
- text overflow
- missing font weights
- unnecessary font loading
- poor responsive behavior

Do not optimize the system only against ideal placeholder content.

## Process of Decision

When establishing typography from scratch:

1. Identify the product and content context.
2. Choose the smallest appropriate font family setup.
3. Define a small type scale.
4. Assign semantic typography roles.
5. Define only the weights actually needed.
6. Pair each role with an appropriate line height.
7. Establish readable measure and wrapping defaults.
8. Add responsive behavior only where useful.
9. Expose the system through the project's existing styling architecture.
10. Validate it using realistic content.
11. Remove unnecessary tokens or variants.

## Rule of Thumb

**Build the smallest typography system that can support the product well.**

Do not create a typography system to demonstrate how many tokens or font styles can exist.

Prefer:

- one primary typeface over unnecessary pairings
- few weights over many
- few semantic sizes over dozens of tokens
- `rem` for scalable typography
- semantic roles over arbitrary size names
- unitless line heights
- readable measures
- fluid sizing where it provides a real benefit
- CSS wrapping over manual line breaks
- real font faces over synthesized weights
- existing project conventions over new abstractions
- real content over ideal examples

**Foundation establishes the starting point. It should be easy to understand, easy to extend, and difficult to misuse.**
