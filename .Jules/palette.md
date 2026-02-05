## 2024-05-23 - Accessibility Patterns in Expense Components
**Learning:** Common pattern of icon-only buttons (Edit, Delete, Archive) and toggle buttons (Shares, Participants) missing accessible names and state indicators (`aria-pressed`).
**Action:** Systematically check for `aria-label` on all Lucide icon buttons and `aria-pressed` on any button that acts as a toggle. Use `aria-label` to provide context (e.g., "Select [Expense Title]" instead of just "Select").
