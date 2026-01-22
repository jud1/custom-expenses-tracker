## 2025-05-15 - Icon-Only Button Accessibility
**Learning:** The application heavily relies on icon-only buttons (Edit, Delete, Archive) which completely lacked accessible names (`aria-label` or `title`), making them invisible to screen reader users.
**Action:** Always verify icon-only buttons have `aria-label` describing the action AND the context (e.g., "Delete Pizza Night expense" instead of just "Delete").
