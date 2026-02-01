# Palette's Journal

## 2024-05-23 - Accessibility in Modals
**Learning:** Modals often lack basic accessibility attributes like `role="dialog"` and `aria-modal="true"`, making them invisible or confusing to screen readers.
**Action:** Always ensure modals have proper roles, labeled by their title, and manage focus correctly (e.g., `autoFocus` on first input).


## 2024-05-23 - Feedback Loops
**Learning:** Button text changes (e.g., "Saving...") are often missed by users.
**Action:** Combine text changes with visual indicators (spinners) and disable the button to prevent double submissions.
