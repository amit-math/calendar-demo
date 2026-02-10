# Accessibility (a11y) Audit — Calendar Demo

## Findings & Remediation Plan

### Critical Issues (WCAG A)

- [x] **1. Modal lacks `role="dialog"` and `aria-modal="true"`**
  - Added `role="dialog"`, `aria-modal="true"`, and `aria-labelledby="modalTitle"` to the modal container

- [x] **2. No focus trap in modal**
  - Added Tab/Shift+Tab focus trap within modal
  - Focus returns to the trigger element on close via `lastFocusedEl`

- [x] **3. Event blocks and clickable elements lack keyboard access**
  - Added `makeClickable()` helper that sets `tabindex="0"`, `role="button"`, `aria-label`, and Enter/Space keydown handlers
  - Applied to: `.event-block`, `.hour-slot`, `.allday-event`, `.allday-cell`, `.mini-cal-day`, `.week-header-day-num`

- [x] **4. Form validation not linked to inputs**
  - Added `required` and `aria-describedby="titleError"` to title input
  - Added `aria-describedby="timeError"` to end time input
  - Added `role="alert"` to error messages
  - Added `aria-invalid="true"` toggling on validation failure/clear

- [x] **5. No landmark regions**
  - `div.top-header` → `<header>`
  - `div.top-header-nav` → `<nav aria-label="Week navigation">`
  - `div.top-header-title` → `<h1>` (proper heading)
  - `div.sidebar` → `<aside aria-label="Mini calendar">`
  - `div.main` → `<main id="mainContent">`

### Serious Issues (WCAG AA)

- [x] **6. Missing visible focus indicators**
  - Added `:focus-visible` styles with blue outline for all interactive elements
  - Event blocks get white outline + blue box-shadow for visibility on colored backgrounds

- [x] **7. Color contrast concerns**
  - Replaced 5 low-contrast colors with darker variants that pass WCAG AA (4.5:1+):
    - `#33b679` → `#0b8043`, `#f4511e` → `#c43e00`, `#e67c73` → `#b7423a`
    - `#7986cb` → `#5264ae`, `#a79b8e` → `#6d6252`

- [x] **8. Touch targets too small**
  - `.nav-btn`: 32px → 36px
  - `.mini-cal-nav .nav-btn`: 24px → 28px
  - `.modal-close`: 32px → 36px

### Moderate Issues (WCAG AA)

- [x] **9. No skip-to-content link**
  - Added visually hidden skip link (`<a href="#mainContent">Skip to calendar</a>`)
  - Appears on focus, styled with accent color

- [x] **10. Mini calendar grid lacks table semantics**
  - Added `role="grid"` and `aria-label="Mini calendar"` to grid container
  - Added `role="columnheader"` with full day name `aria-label` to day-of-week headers
  - Added `role="gridcell"` to day cells

- [x] **11. Live region for dynamic content updates**
  - Added `aria-live="polite"` to header title element
  - Week navigation changes are now announced to screen readers

- [x] **12. Event blocks need accessible names**
  - Timed events: `aria-label="Meeting, 9 AM to 10 AM"`
  - All-day events: `aria-label="Holiday, all day"`

## Review

All 12 accessibility issues have been remediated in `calendar.html`. Changes were kept minimal — no structural rewrites, just targeted additions:

- **5 HTML attribute additions** (roles, ARIA, semantic elements)
- **1 new JS helper** (`makeClickable`) applied across all interactive elements
- **1 focus trap** with focus restore for the modal
- **CSS additions** for focus indicators and skip link
- **Color palette update** for WCAG AA contrast compliance
- **Touch target size increases** (modest, layout-preserving)

The app now supports keyboard-only navigation, screen readers, and visible focus for all interactive elements.
