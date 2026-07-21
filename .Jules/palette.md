## 2026-07-21 - [Radio Button Accessibility]
**Learning:** [When using RadioButton in Jetpack Compose inside a Row, setting an onClick on the RadioButton itself makes the accessibility framework report two separate clickable areas, which is confusing for screen readers.]
**Action:** [Use Modifier.selectable(role = Role.RadioButton) on the parent Row element instead, and pass onClick = null to the nested RadioButton. This ensures the entire row functions correctly as a single RadioButton for users utilizing screen readers.]
