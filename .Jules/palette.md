## 2024-07-24 - [Radio Button Selection Row]
**Learning:** For Jetpack Compose Radio Button accessibility, wrapping the `RadioButton` in a `Row` and setting the row's `Modifier.clickable` does not properly communicate the radio button state and role to accessibility services like TalkBack.
**Action:** Use `Modifier.selectable(role = Role.RadioButton)` on the parent `Row` and set the nested `RadioButton`'s `onClick` to `null`. This ensures screen readers correctly identify the entire row's touch target as a selectable radio button.
