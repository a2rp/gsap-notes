# Chapter 035: Accessibility and Reduced-Motion Support

## Learning goals

You will respect the user's reduced-motion preference, keep essential content available without animation, preserve keyboard access, and audit motion for clarity and comfort.

## 1. Motion should support understanding

Animation can show cause and effect, connect a control to its result, or guide attention. It can also distract, delay access, or cause discomfort. Keep motion purposeful, avoid unnecessary parallax and looping, and let people use the interface without waiting for decorative movement.

## 2. Respect `prefers-reduced-motion`

Use `gsap.matchMedia()` to create motion only when the user has not requested reduced motion:

```js
const mm = gsap.matchMedia();

mm.add("(prefers-reduced-motion: no-preference)", () => {
  gsap.from(".decorative-shape", {
    y: 18,
    opacity: 0,
    duration: 0.45,
    stagger: 0.06
  });
});
```

When the preference changes to reduced motion, GSAP reverts animations created in that handler. The content should already have a useful static appearance. Do not make the only copy or a necessary control invisible until a tween completes.

For CSS animations and transitions, also provide a CSS media-query alternative:

```css
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after {
    scroll-behavior: auto;
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
  }
}
```

Use broad reset rules carefully; a focused project may instead disable only its decorative transitions. Test that essential state changes remain clear.

## 3. Keep controls accessible

- Ensure buttons and links can be reached and used with a keyboard.
- Do not remove focus outlines without an equally visible focus style.
- Do not communicate important state only through movement or color.
- Keep text content present even when a decorative animation does not run.
- Avoid moving focus automatically just because an animation finishes.
- For live status updates, use an appropriate accessible status pattern rather than relying only on visual timing.

A draggable interaction should have another control method such as buttons or keyboard support. A scroll-driven section should remain readable when it is not pinned or animated.

## 4. Use motion sparingly

Prefer short, predictable transitions for small interface feedback. Avoid rapid flashing, repeated large movement, and motion that competes with reading. Test at reduced motion, keyboard-only, small-screen, and slow-device settings.

## Exercises

1. Which media query detects a user who has not requested reduced motion?
2. Why should essential content not begin hidden in CSS?
3. Name two ways to make a control usable without precise pointer movement.
4. Why should focus not move automatically after a decorative animation?

## Challenge

Take a page with an animated hero, a looping decorative element, and a draggable card. Respect reduced motion, stop or remove the loop for users who request less motion, keep the content visible by default, and add keyboard-operable controls for the card.

## Answers

1. `(prefers-reduced-motion: no-preference)`.
2. If JavaScript fails or motion is disabled, users may never see or access the content.
3. Buttons, keyboard controls, or a range input.
4. Unexpected focus movement can confuse keyboard and screen-reader users.

**Starting pattern:**

```js
const mm = gsap.matchMedia();
mm.add("(prefers-reduced-motion: no-preference)", () => {
  gsap.from(".hero-decoration", { y: 12, opacity: 0, duration: 0.4 });
  // Start optional looping decoration only in this condition.
});
```

## Further reading

- [GSAP accessibility guide](https://gsap.com/resources/a11y/)
- [GSAP `matchMedia()`](https://gsap.com/docs/v3/GSAP/gsap.matchMedia/)
- [MDN: `prefers-reduced-motion`](https://developer.mozilla.org/en-US/docs/Web/CSS/@media/prefers-reduced-motion)
