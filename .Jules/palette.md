## 2024-05-22 - Accessibility in Data Grids
**Learning:** Icon-only buttons in lists (like Edit/Delete) are common but often lack accessible names, making them invisible to screen readers.
**Action:** Always add `aria-label` to icon buttons and ensure they are visible on keyboard focus (using `focus-within` on parent containers if they are hidden by default).
