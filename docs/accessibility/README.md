# Accessibility

Accessibility is a completion requirement, not an optional enhancement.

Every component must consider:

- Keyboard navigation and focus order
- Visible `:focus-visible` treatment
- Accessible name, role, value, and state
- Label, description, and error association
- Sufficient color contrast in both themes
- Disabled and loading semantics
- Reduced-motion behavior
- Automated axe or equivalent checks

Reka UI behavior should be preserved by wrappers unless a documented, tested reason exists to change it.
