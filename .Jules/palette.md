## 2025-02-18 - Modal Accessibility Gaps
**Learning:** Modals in the application lack fundamental accessibility attributes (`role="alertdialog"`, `aria-modal`) and focus management, and often use icon-only buttons without `aria-label`.
**Action:** When touching modal components, ensure `role`, `aria-modal`, `aria-labelledby`, `aria-describedby` are present, focus is trapped/managed (specifically handling Escape key and initial focus), and all icon buttons have labels.
