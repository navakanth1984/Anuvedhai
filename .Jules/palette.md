## 2024-05-18 - [Compose Jetpack RadioButton Row Accessibility]
**Learning:** Using `Modifier.clickable` on a `Row` containing a `RadioButton` with its own `onClick` causes accessibility issues because screen readers see nested touch targets.
**Action:** Use `Modifier.selectable` with `role = Role.RadioButton` on the parent `Row` and set the nested `RadioButton` onClick to `null` to ensure the entire row is treated as a single, accessible radio button.
