---
'@artisanpack-ui/vue': patch
---

Combobox: forward `aria-label`, `aria-labelledby`, `aria-describedby` and `autocomplete` to the input instead of the root wrapper, so an `aria-label` names the control when there is no `label` prop. A passed `aria-describedby` is combined with the hint and error ids.
