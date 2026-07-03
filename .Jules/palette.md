## 2024-05-24 - Jetpack Compose Radio Button Accessibility
**Learning:** By default, wrapping a `RadioButton` inside a `Row` and making the `Row` `clickable` splits the accessibility focus/target for screen readers. They read the Row text separately from the RadioButton state.
**Action:** Use `Modifier.selectable(role = Role.RadioButton)` on the parent `Row` and set the nested `RadioButton`'s `onClick` to `null`. This ensures screen readers correctly identify the entire row's touch target as a selectable radio button and read its state appropriately.
