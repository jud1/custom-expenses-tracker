## 2024-05-23 - Accessibility in Reusable Modals
**Learning:** Reusable modal components often lack basic accessibility features like focus trapping, proper ARIA roles (`role="dialog"`, `aria-modal="true"`), and `Escape` key handling. This forces every usage to either reimplement them or, more likely, ignore them.
**Action:** When creating or refactoring "dumb" UI components, always include these "invisible" features by default. It's a high-leverage way to improve the entire app's accessibility.
