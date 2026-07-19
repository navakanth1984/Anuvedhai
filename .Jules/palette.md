## 2024-03-05 - [Accessibility]
**Learning:** [Jetpack Compose Radio Button groups without explicit row-level selectable modifier negatively impact screen reader experiences by not clearly associating the selectable row behaviour with the actual RadioButton element.]
**Action:** [When implementing custom radio button structures with Row in Jetpack Compose, apply Modifier.selectable(role = Role.RadioButton) to the parent Row and set the child RadioButton's onClick to null.]
