## 2026-02-03 - Keyboard Visibility for Hover Actions
**Learning:** Hidden action buttons (using `opacity-0 group-hover:opacity-100`) are invisible to keyboard users even when focused.
**Action:** Always add `focus-within:opacity-100` to the container of such actions so they appear when a user tabs into them.
