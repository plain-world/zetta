---
status: accepted
---

# Keep Reka UI behind the Zetta component boundary

Product code should use Zetta components such as `ZtDialog` and `ZtSelect` rather than importing Reka UI directly. The boundary gives Zetta ownership of naming, defaults, styling, accessibility policy, and future migration cost, while a deliberately limited primitive escape hatch remains available for advanced composition.
