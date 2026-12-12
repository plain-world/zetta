---
status: accepted
---

# Use Vue and Reka UI as the component foundation

Zetta uses Vue 3 and TypeScript for its first implementation, with Reka UI supplying headless interaction and accessibility primitives. This keeps Zetta aligned with the target product stack while avoiding reimplementation of difficult behaviors such as focus management, keyboard navigation, and composite widget semantics; Zetta owns the visual language and product-facing API above that layer.
