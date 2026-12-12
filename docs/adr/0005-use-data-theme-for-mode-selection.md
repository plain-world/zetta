---
status: accepted
---

# Use data-theme as the theme contract

Zetta applies `light` or `dark` through a `data-theme` attribute on the root element; `system` is a user mode that resolves to one of those two themes. This gives themes a semantic, inspectable contract, avoids making a generic `.dark` class part of the public API, and keeps CSS variable overrides centralized.
