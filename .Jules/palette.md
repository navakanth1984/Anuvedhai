## 2024-07-12 - Jetpack Compose Radio Button Accessibility
**Learning:** For Jetpack Compose Radio Buttons, setting `onClick` directly on the `RadioButton` combined with `Modifier.clickable` on a parent `Row` leads to confusing touch targets and poor screen reader support, as the screen reader treats them as separate interactive elements.
**Action:** Use `Modifier.selectable(role = Role.RadioButton)` on the parent `Row` and set the nested `RadioButton`'s `onClick` to `null`. This ensures the entire row is announced and acts as a single cohesive selectable item.
