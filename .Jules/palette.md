## 2024-07-16 - Make whole row a selectable RadioButton
**Learning:** For Jetpack Compose Radio Button accessibility, screen readers might not identify the entire row's touch target as a selectable radio button if `Modifier.clickable` is used on the Row instead of `Modifier.selectable`.
**Action:** Use `Modifier.selectable(role = Role.RadioButton)` on the parent `Row` and set the nested `RadioButton`'s `onClick` to `null`. This ensures screen readers correctly identify the entire row's touch target as a selectable radio button.
