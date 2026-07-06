## 2024-07-06 - Compose Radio Button Touch Targets
**Learning:** Screen readers might not correctly identify or activate touch targets for radio buttons if the entire row isn't treated as a single selectable entity using `Modifier.selectable` and `role = Role.RadioButton`.
**Action:** Use `Modifier.selectable(role = Role.RadioButton)` on the parent `Row` of a `RadioButton` and set the `RadioButton`'s `onClick` to `null`.
