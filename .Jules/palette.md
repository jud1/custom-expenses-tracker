## 2026-01-26 - [Toggle Button Accessibility]
**Learning:** Custom toggle buttons (using `button` elements) must explicitly communicate their state to assistive technologies using `aria-pressed`. Visual cues like border colors are insufficient for screen reader users.
**Action:** When creating or modifying custom toggle buttons, always ensure `aria-pressed` reflects the selection state, and verify with a screen reader or accessibility audit tool.
