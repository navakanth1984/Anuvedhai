## 2024-07-23 - Jetpack Compose RadioButton Accessibility
**Learning:** In Jetpack Compose, using `Modifier.clickable` on a `Row` containing a `RadioButton` creates nested clickable elements that can confuse screen readers. Screen readers may not correctly identify the entire row as a selectable radio button.
**Action:** Use `Modifier.selectable(role = Role.RadioButton)` on the parent `Row` and set the nested `RadioButton`'s `onClick` to `null`. This ensures screen readers correctly identify the entire row's touch target as a selectable radio button.
