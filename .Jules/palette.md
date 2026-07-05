## 2024-05-19 - [Jetpack Compose Radio Button Accessibility]
**Learning:** For Jetpack Compose Radio Button accessibility, using `Modifier.clickable` on the parent `Row` with `RadioButton` nested causes screen readers to misidentify the selectable area and role, or sometimes double-read elements.
**Action:** Use `Modifier.selectable(role = Role.RadioButton)` on the parent `Row` and set the nested `RadioButton`'s `onClick` to `null`. This ensures screen readers correctly identify the entire row's touch target as a selectable radio button.
