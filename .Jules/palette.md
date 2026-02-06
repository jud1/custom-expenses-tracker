## 2024-05-23 - Modal Accessibility
**Learning:** Modals in this codebase are implemented as raw `div`s with fixed positioning, lacking semantic roles and ARIA attributes.
**Action:** When touching modal components, always add `role="dialog"`, `aria-modal="true"`, and ensure focus management (autofocus) and labelling are present.

## 2024-05-23 - Async Buttons
**Learning:** Async actions (like form submission) often lack visual feedback. `Loader2` from `lucide-react` with `animate-spin` is a reliable pattern.
**Action:** Always wrap async handlers to set a loading state and disable the button + show a spinner.
