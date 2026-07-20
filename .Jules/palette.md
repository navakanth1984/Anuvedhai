## 2026-07-20 - [Radio Button Touch Targets]
**Learning:** [In Jetpack Compose, using `Modifier.clickable` on a `Row` containing a `RadioButton` with its own `onClick` handler causes screen readers to misinterpret the focus and selection state, as they see two separate interactive elements.]
**Action:** [Use `Modifier.selectable(role = Role.RadioButton)` on the parent `Row` and set the nested `RadioButton`'s `onClick` to `null`. This ensures screen readers correctly identify the entire row's touch target as a selectable radio button.]
