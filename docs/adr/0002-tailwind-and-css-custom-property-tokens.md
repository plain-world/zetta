---
status: accepted
---

# Use Tailwind as the styling implementation and CSS properties as runtime tokens

Zetta uses Tailwind CSS v4 to compose component styles, while CSS custom properties prefixed with `--zt-` remain the runtime source of truth for theme values. This combines fast, consistent implementation with framework-agnostic semantic tokens, allowing light/dark themes and future styling consumers without making Tailwind configuration a consumer requirement.
