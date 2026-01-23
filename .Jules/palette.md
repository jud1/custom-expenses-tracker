## 2026-01-23 - Accessibility in Component Libraries
**Learning:** Icon-only buttons (like those using `lucide-react`) often lack accessible names by default. This makes them invisible to screen readers, especially when used in lists or actions.
**Action:** Always verify icon-only buttons have an `aria-label` describing the action (e.g., "Edit expense", "Delete expense"). For dynamic items, include the item name in the label (e.g., "Select [Item Name]") to provide context.
