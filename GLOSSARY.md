# Zetta Design System

Zetta is a Vue design system for modern enterprise web applications. This glossary defines the language used by the design, component, documentation, and product teams.

## System language

**Design system**:
A shared language of design decisions, implementation, guidance, and reusable interface patterns.
_Avoid_: Component library, UI kit when referring to the whole system.

**Component library**:
The implemented collection of reusable UI components exposed by Zetta.
_Avoid_: Design system when referring only to code.

**Primitive**:
A low-level building block that provides composable structure or interaction behavior without prescribing a complete product-facing visual treatment.
_Avoid_: Finished component.

**Component**:
A reusable, product-facing UI building block with a defined visual treatment, API, states, and accessibility behavior.
_Avoid_: Widget when discussing Zetta APIs.

**Pattern**:
A documented solution for a recurring multi-component workflow or page structure.
_Avoid_: Component for a composition such as search and filter or a settings form.

**Proof surface**:
The representative application area used to validate whether Zetta works in a realistic product workflow.
_Avoid_: Demo page when the area is being used as an acceptance environment.

## Tokens and themes

**Design token**:
A named value that represents a reusable design decision such as color, spacing, typography, radius, or motion.
_Avoid_: Magic value.

**Primitive token**:
A raw palette or measurement value that is not tied to a specific interface meaning.
_Avoid_: Base color when the value is part of the token system.

**Semantic token**:
A token named for its interface meaning, such as surface, primary text, focus, or destructive action.
_Avoid_: Component color.

**Component token**:
A narrowly scoped token used when a component needs a deliberate adjustment beyond the shared semantic vocabulary.
_Avoid_: Private token when the token is part of a supported theme contract.

**Theme**:
A complete set of token values that gives the interface a coherent visual mode.
_Avoid_: Color scheme when typography, spacing, or other values are also affected.

**Mode**:
The user's theme selection: `light`, `dark`, or `system`.
_Avoid_: Theme when referring to the user's preference rather than token values.

## Component behavior

**Variant**:
A named component option that changes its semantic purpose or visual emphasis, such as `primary`, `secondary`, or `destructive`.
_Avoid_: Color when the choice represents meaning.

**State**:
A component condition that communicates interaction or availability, such as focus, disabled, loading, error, or selected.
_Avoid_: Variant when the condition is transient or interaction-driven.

**Escape hatch**:
A deliberate extension point that lets a consumer handle a legitimate case not covered by the standard component API.
_Avoid_: Unrestricted customization.

**Consumer**:
An application or package that imports and uses Zetta.
_Avoid_: Client when referring to software integration.

**Headless primitive**:
A primitive that supplies behavior and accessibility semantics while leaving the visual presentation to its consumer.
_Avoid_: Unstyled component when the primitive includes meaningful interaction logic.
