## 2024-05-18 - [Fix Radio Button Touch Target A11y]
**Learning:** [Jetpack Compose RadioButtons nested inside clickable Rows often lead to disjointed or duplicate semantic trees. Screen readers may read the Row and RadioButton separately, causing confusion.]
**Action:** [Use Modifier.selectable(role = Role.RadioButton) on the parent Row, and set the nested RadioButton's onClick parameter to null. This merges the semantics, creating a single, accessible touch target that properly announces its role and state.]
