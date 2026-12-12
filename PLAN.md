# Zetta Design System Plan

## Vision

Zetta is an internal, modern enterprise design system for Vue applications. It provides a calm, precise, medium-to-compact interface language with first-class light and dark themes, accessible behavior, and predictable APIs for product teams and AI-assisted development.

Zetta is not a visual copy of Astryx. It takes inspiration from the useful system-level ideas behind mature design systems—semantic tokens, accessible primitives, composable components, documentation, and proven patterns—while establishing its own visual identity and API.

## Confirmed decisions

- Product-oriented internal system first; designed to grow into a shared platform.
- Vue 3 + TypeScript + Vite for the first implementation.
- Reka UI provides headless behavior and accessibility primitives.
- Tailwind CSS is the implementation styling layer.
- Runtime themes use framework-agnostic CSS custom properties.
- Primary package: `@zetta/ui`.
- Public Vue components use the `Zt` prefix (`ZtButton`, `ZtDialog`).
- CSS classes and tokens use the `zt-` / `--zt-` prefixes.
- One package initially; split packages only when a real versioning or reuse need appears.
- Documentation uses Storybook plus Markdown.
- Proof surface: an Enterprise Operations Dashboard.
- Target: modern desktop and responsive tablet web applications.
- Official themes: `light` and `dark`; user modes: `light`, `dark`, and `system`.
- Browser target: modern browsers; no Internet Explorer or legacy-browser support.
- Initial release remains `0.x` until the core system is proven.
- Code and documentation use the MIT license.

## Repository target

```text
zetta/
├── apps/
│   ├── docs/                    # Storybook and documentation app
│   └── playground/              # Enterprise Operations Dashboard
├── packages/
│   └── ui/
│       ├── src/
│       │   ├── components/
│       │   ├── composables/
│       │   ├── primitives/
│       │   ├── styles/
│       │   ├── tokens/
│       │   └── utilities/
│       └── package.json
├── docs/
│   ├── accessibility/
│   ├── adr/
│   ├── components/
│   ├── foundations/
│   └── patterns/
├── GLOSSARY.md
├── PLAN.md
├── package.json
└── pnpm-workspace.yaml
```

## Delivery phases

### Phase 0 — Repository and decisions

- Create the pnpm workspace and package boundaries.
- Pin the supported Vue, TypeScript, Vite, Tailwind, Reka UI, and tooling versions.
- Add formatting, linting, type-checking, and test conventions.
- Add the glossary and accepted architecture decisions.
- Add the MIT license.

**Exit criteria:** the workspace installs, runs, and documents its conventions without any UI implementation yet.

### Phase 1 — Tokens, themes, and tooling

- Define primitive color, spacing, radius, shadow, typography, motion, and sizing tokens.
- Define semantic tokens for canvas, surfaces, text, borders, actions, focus, and statuses.
- Add `light` and `dark` theme values using `data-theme` on the root element.
- Implement the `light`, `dark`, and `system` mode composable.
- Configure Tailwind v4 to consume Zetta tokens.
- Produce distributable CSS without requiring consumers to configure Tailwind.
- Set up Storybook with theme switching.

**Exit criteria:** a blank consumer can import `@zetta/ui/styles.css`, switch themes, and see the token showcase in Storybook.

### Phase 2 — Core action and form components

Implement, in dependency order:

- Typography primitives
- `ZtButton`
- `ZtIconButton`
- `ZtBadge`
- `ZtLabel`
- `ZtField`
- `ZtInput`
- `ZtTextarea`
- `ZtCheckbox`
- `ZtRadioGroup`
- `ZtSwitch`

Each component must define its public API, relevant states, theme behavior, keyboard behavior, stories, and tests.

**Exit criteria:** a representative settings form can be built without importing Reka UI directly.

### Phase 3 — Overlay, navigation, and data display

- `ZtSelect` and `ZtCombobox`
- `ZtTooltip` and `ZtPopover`
- `ZtDialog` and `ZtDrawer`
- `ZtTabs`
- Breadcrumbs and navigation primitives
- Table structure and styling
- Pagination
- Loading, empty, error, and alert feedback components

Advanced table behavior such as sorting, filtering, and virtualization is intentionally incremental rather than part of the first table contract.

**Exit criteria:** common enterprise workflows can be composed from Zetta components and patterns.

### Phase 4 — Proof surface

Build the Enterprise Operations Dashboard with:

- Application shell, sidebar, and header
- Metric cards
- Search and filter bar
- Data table
- Settings form
- Confirmation dialog
- Loading, empty, and error states
- Light/dark/system mode switcher

The proof surface must expose friction in the component APIs. It is a validation environment, not a product commitment.

**Exit criteria:** the dashboard can be built without one-off visual primitives that should have been part of Zetta.

### Phase 5 — Documentation, accessibility, and quality gates

- Document foundations, components, patterns, accessibility, and contribution rules.
- Add Storybook stories for all public components and relevant states.
- Add Vitest and Vue Test Utils coverage for component logic and rendering contracts.
- Add Playwright interaction and screenshot smoke tests.
- Add axe-based accessibility checks.
- Add lint, type-check, unit test, package build, and Storybook build CI jobs.
- Review all components in both themes and at tablet widths.

**Exit criteria:** the quality gates pass and a new developer can build the proof surface from the documentation.

### Phase 6 — Internal release

- Build ESM, declarations, and distributable CSS.
- Verify `pnpm add @zetta/ui`-style local consumption.
- Publish an internal `0.x` release or workspace version.
- Record known limitations and migration expectations.
- Establish ownership and a component intake process.

**Exit criteria:** one or more product applications can consume Zetta without depending on internal source paths.

## Component contract

### Definition of ready

A component may enter implementation only when it has:

- A concrete product use case
- An initial public API
- Known Reka UI primitive dependencies, if any
- Required states
- Accessibility expectations
- A Storybook or proof-surface example
- An owner

### Definition of done

A component is complete only when it has:

- Public implementation and TypeScript API
- Relevant default, hover, focus, active, disabled, loading, and error states
- Light and dark theme coverage
- Keyboard and screen-reader behavior
- Unit or interaction tests
- Storybook story and usage guidance
- At least one proof-surface usage
- No lint, type-check, or build warnings

## Token architecture

Zetta uses three token layers:

```text
Primitive tokens   raw palette and measurements
Semantic tokens    meaning in the interface
Component tokens   narrowly scoped component adjustments
```

Examples:

```css
--zt-blue-500
--zt-color-bg-surface
--zt-color-action-primary
--zt-button-primary-bg
```

Components should consume semantic tokens. Primitive tokens are not a public styling contract, and component tokens are introduced only when semantic tokens cannot express a legitimate component-specific need.

## Consumer contract

The intended minimum experience is:

```bash
pnpm add @zetta/ui
```

```ts
import '@zetta/ui/styles.css'
```

```vue
<script setup lang="ts">
import { ZtButton } from '@zetta/ui'
</script>

<template>
  <ZtButton variant="primary">Save</ZtButton>
</template>
```

Consumers should use Zetta components rather than importing Reka UI primitives directly. A deliberately small primitive/adapter escape hatch may exist, but it must not become the default application API.

## Success criteria

The first release succeeds when:

1. The package can be installed and consumed locally.
2. Consumers do not need Tailwind configuration for Zetta styles.
3. `light`, `dark`, and `system` modes work consistently.
4. Core components have predictable, semantic APIs.
5. Reka UI does not leak into ordinary product code.
6. The proof dashboard can be built with Zetta.
7. Documentation is actionable for a new developer.
8. Lint, type-check, tests, package build, and Storybook build pass.
