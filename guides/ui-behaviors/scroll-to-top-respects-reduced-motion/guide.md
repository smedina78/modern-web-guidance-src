---
name: scroll-to-top-respects-reduced-motion
description: Add a smooth scroll-to-top button that automatically disables animation when user prefers reduced motion
web-feature-ids:
  - scroll-behavior
  - prefers-reduced-motion
---

# Scroll-to-top button that respects reduced motion

A smooth scroll-to-top button is a common UX pattern that helps users quickly return to the top of long pages. When implementing this, it's important to respect the user's `prefers-reduced-motion` preference by disabling the smooth scrolling animation when the user has requested reduced motion.

## Implementation

### 1. Basic scroll-to-top button structure

```html
<button
  id="scroll-to-top"
  class="scroll-to-top"
  aria-label="Scroll to top"
  hidden
>
  <svg
    aria-hidden="true"
    width="24"
    height="24"
    viewBox="0 0 24 24"
    fill="none"
    stroke="currentColor"
    stroke-width="2"
  >
    <path d="M18 15l-6-6-6 6" stroke-linecap="round" stroke-linejoin="round" />
  </svg>
</button>
```

> [!NOTE]
> The button is initially `hidden` and will be shown when the user scrolls down past a threshold.

### 2. Show/hide button based on scroll position

```javascript
const scrollToTopButton = document.getElementById("scroll-to-top");
const SHOW_THRESHOLD = 100; // pixels from top

function updateButtonVisibility() {
  if (window.scrollY > SHOW_THRESHOLD) {
    scrollToTopButton.hidden = false;
  } else {
    scrollToTopButton.hidden = true;
  }
}

window.addEventListener("scroll", updateButtonVisibility, { passive: true });
// Also check on load
updateButtonVisibility();
```

> [!NOTE]
> Using `passive: true` on the scroll listener improves scroll performance by telling the browser the handler won't call `preventDefault()`.

### 3. Smooth scroll to top with reduced motion support

```javascript
function scrollToTop() {
  const prefersReducedMotion = window.matchMedia(
    "(prefers-reduced-motion: reduce)",
  ).matches;

  if (prefersReducedMotion) {
    // Instant scroll when user prefers reduced motion
    window.scrollTo({ top: 0, behavior: "auto" });
  } else {
    // Smooth scroll when user allows animations
    window.scrollTo({ top: 0, behavior: "smooth" });
  }
}

document.getElementById("scroll-to-top").addEventListener("click", scrollToTop);
```

> [!IMPORTANT]
> The `prefers-reduced-motion` media query is checked at the moment of the click, not once at load time. This ensures the button respects changes to the preference made during the session (e.g., user changes system setting).

### 4. Optional: Listen for preference changes during the session

```javascript
const mediaQuery = window.matchMedia("(prefers-reduced-motion: reduce)");

function handlePreferenceChange(event) {
  // Optional: Update UI or state when preference changes
  console.log("Reduced motion preference changed:", event.matches);
}

mediaQuery.addEventListener("change", handlePreferenceChange);

// Cleanup on page unload (optional, good practice)
window.addEventListener("beforeunload", () => {
  mediaQuery.removeEventListener("change", handlePreferenceChange);
});
```

## Styling

```css
.scroll-to-top {
  position: fixed;
  bottom: 1.5rem;
  right: 1.5rem;
  z-index: 1000;
  width: 44px;
  height: 44px;
  border: none;
  border-radius: 50%;
  background-color: var(--color-brand, #0066cc);
  color: white;
  cursor: pointer;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.15);
  display: flex;
  align-items: center;
  justify-content: center;
  transition:
    opacity 0.2s ease,
    transform 0.2s ease,
    background-color 0.2s ease;
}

.scroll-to-top:hover {
  background-color: var(--color-brand-hover, #0055aa);
  transform: translateY(-2px);
}

.scroll-to-top:focus-visible {
  outline: 3px solid var(--color-focus, #ffcc00);
  outline-offset: 2px;
}

.scroll-to-top[hidden] {
  display: none;
}

/* Reduced motion: disable transitions on the button itself when user prefers reduced motion */
@media (prefers-reduced-motion: reduce) {
  .scroll-to-top {
    transition: none;
  }
}
```

## Accessibility

- **ARIA label**: The button has `aria-label="Scroll to top"` for screen readers.
- **Focus management**: `:focus-visible` provides a visible focus ring for keyboard users.
- **Semantic HTML**: Uses a `<button>` element for native keyboard support and screen reader semantics.
- **Reduced motion**: Respects `prefers-reduced-motion` both for the scroll animation and the button's own transitions.
- **Focus trap not needed**: The button doesn't trap focus; it's a simple action button.

## Styling considerations

- **Size**: Minimum 44x44px touch target (WCAG AA).
- **Contrast**: Ensure sufficient contrast between button background and icon (WCAG AA 4.5:1).
- **Position**: Fixed bottom-right, away from content, with sufficient z-index.
- **Transition**: Smooth opacity/transform transitions for show/hide (disabled when reduced motion).

## Further Exploration

- [smooth-scrolling](/guides/ui-behaviors/smooth-scrolling) — Implement smooth scrolling for anchor links.
- [prefers-reduced-motion](/guides/ui-behaviors/prefers-reduced-motion) — Comprehensive guide to respecting reduced motion.
- [scroll-restoration](/guides/ui-behaviors/scroll-restoration) — Restore scroll position on navigation.
