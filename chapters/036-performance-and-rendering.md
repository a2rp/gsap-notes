# Chapter 036: Improve Animation Performance and Rendering

## Learning goals

You will choose efficient properties as a starting point, reuse animation helpers for frequent input, limit unnecessary work, and profile before optimizing.

## 1. Start with transforms and opacity

For many interface effects, transforms and opacity are good first choices:

```js
gsap.to(".card", { x: 20, scale: 1.02, opacity: 0.95, duration: 0.25 });
```

Changing layout properties such as width or margins may require the browser to recalculate layout for surrounding content. That may be correct for an expanding panel, but a visual nudge can often use `x` or `y`. The fastest choice depends on the page and browser; measure the actual result rather than relying on a universal rule.

## 2. Reuse helpers for high-frequency input

Creating a new tween on every pointer event can produce unnecessary work. `gsap.quickTo()` creates a reusable function that smoothly updates one property:

```js
const moveCursorX = gsap.quickTo(".cursor", "x", {
  duration: 0.2,
  ease: "power3"
});

document.addEventListener("pointermove", (event) => {
  moveCursorX(event.clientX);
});
```

This helper is useful for cursor-following visuals and other frequently changing values. Remove event listeners when the component is destroyed, and do not use a custom cursor as the only pointer indicator.

## 3. Keep the number of active effects reasonable

- Avoid dozens of infinite animations running off-screen.
- Use `gsap.context()` or a framework integration to clean up removed components.
- Stagger large groups thoughtfully instead of animating thousands of nodes at once.
- Do not do expensive DOM work, network requests, or repeated layout measurements inside `onUpdate`.
- Use `will-change` sparingly; too many promoted layers can use memory and hurt performance.

GSAP already coordinates updates with the browser's animation frame cycle. Do not add another `setInterval()` loop to update the same properties.

## 4. Profile the real page

Use browser developer tools to inspect frame rate, layout, paint, memory, and long tasks. Test on a lower-powered device and a real page, not only a small isolated demo. If a property change is expensive, simplify the effect or reduce the number of moving targets.

## 5. Balance visual quality and responsiveness

A slightly simpler animation that responds immediately is often better than a complex effect that causes dropped frames. Respect reduced-motion preferences and stop work when the animation is no longer needed.

## Exercises

1. Which properties are a useful first choice for a visual nudge?
2. Why can changing layout dimensions be more expensive than translating an element?
3. What does `gsap.quickTo()` help with?
4. Why should `will-change` be used sparingly?
5. Name one way to measure performance rather than guessing.

## Challenge

Build a cursor-following decorative dot with `gsap.quickTo()`. Compare it to creating a new `gsap.to()` on every pointer event. Profile both versions, ensure the cursor is not the only way to interact with the page, and remove the listener during cleanup.

## Answers

1. Transform shortcuts such as `x` and `y`, plus `opacity`.
2. Layout changes may require recalculating how surrounding elements fit in the document.
3. It provides a reusable setter-like tween function for rapidly changing one property.
4. Promoting too many layers can consume memory and create extra rendering overhead.
5. Use the browser performance panel or rendering tools on the target device.

## Further reading

- [GSAP `quickTo()`](https://gsap.com/docs/v3/GSAP/gsap.quickTo/)
- [GSAP ticker](https://gsap.com/docs/v3/GSAP/gsap.ticker/)
- [Chrome DevTools Performance](https://developer.chrome.com/docs/devtools/performance/)
