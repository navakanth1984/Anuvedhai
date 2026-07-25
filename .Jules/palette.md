## 2024-05-24 - RadioButton Accessibility Fix
**Learning:** When using Jetpack Compose Radio Buttons, attaching the click listener directly to the RadioButton can make the touch target too small and cause screen reader issues. Using `Modifier.selectable(role = Role.RadioButton)` on the parent `Row` and setting the nested `RadioButton`'s `onClick` to `null` is a crucial accessibility pattern.
**Action:** Always check `RadioButton` implementations in Jetpack Compose to ensure the parent layout is handling the selection state and semantics.
