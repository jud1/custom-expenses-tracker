## 2026-01-29 - Modal Accessibility Pattern
**Learning:** Modals in this application (like `AddExpenseModal`) lack basic accessibility attributes (`role="dialog"`, `aria-modal`, `aria-labelledby`) and focus management (Escape key, initial focus).
**Action:** When working on other modals, check for these attributes and implement `useEffect` for Escape key handling and `autoFocus` on the first input.
