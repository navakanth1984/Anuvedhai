## 2024-07-08 - Accessible Radio Button Touch Targets
**Learning:** When building Radio Buttons in Jetpack Compose, wrapping the `RadioButton` and its label (e.g., in a `Row`) with `Modifier.clickable` creates an inaccessible touch target for screen readers because the semantics of the `RadioButton` are not propagated to the `Row`.
**Action:** Use `Modifier.selectable(role = Role.RadioButton)` on the parent `Row` and set the nested `RadioButton`'s `onClick` parameter to `null`. This ensures the entire row is treated as a single, accessible radio button touch target by screen readers.
