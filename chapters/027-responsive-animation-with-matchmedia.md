# Chapter 027: Build Responsive Animations with `matchMedia()`

## Learning goals

You will create different animation setups for different media queries, share conditions when values differ, respect reduced-motion preferences, and clean up responsive animations when conditions change.

## 1. Why responsive animation matters

An animation that fits a wide desktop may be too large, too long, or awkward on a narrow phone. A user may also ask the operating system to reduce motion. CSS media queries can change layout, while `gsap.matchMedia()` can create or revert GSAP animations based on matching media queries.

## 2. Add a media-query-specific animation

```js
const mm = gsap.matchMedia();

mm.add("(min-width: 800px)", () => {
  gsap.to(".hero-art", { x: 120, rotation: 4, duration: 0.8 });
});
```

The handler runs when the query matches. When it stops matching, GSAP animations and ScrollTriggers created inside the handler are reverted automatically. The handler can run again if the browser crosses the breakpoint later.

## 3. Share setup with conditions

When desktop and mobile behavior mostly share code, define named conditions and choose values from them:

```js
const mm = gsap.matchMedia();

mm.add({
  desktop: "(min-width: 800px)",
  reduceMotion: "(prefers-reduced-motion: reduce)"
}, (context) => {
  const { desktop, reduceMotion } = context.conditions;
  gsap.to(".hero-art", {
    x: desktop ? 120 : 24,
    duration: reduceMotion ? 0 : 0.7
  });
});
```

The handler runs when at least one condition matches and receives booleans indicating which conditions match. Here, the desktop distance changes with viewport width, while reduced motion avoids a prolonged movement. A real interface should still offer a clear static final state.

## 4. Scope selectors and revert when finished

You can pass an element or component ref as a scope so selector text only matches descendants of that container. If the setup is no longer needed, call `mm.revert()` to revert the animations and ScrollTriggers it recorded.

You may return a cleanup function from the handler for your own non-GSAP resources. GSAP will revert its recorded animations when conditions stop matching; do not manually revert the same context from the returned cleanup function.

## 5. Avoid duplicate responsive setups

Do not add new `matchMedia()` instances on every resize event. Create one setup for the component lifecycle, let it manage the media-query changes, and revert it when the component is removed. For React, combine responsive media matching with the React cleanup pattern covered in a later chapter.

## Exercises

1. What happens to recorded animations when a media query stops matching?
2. What is the advantage of named conditions in one `mm.add()` call?
3. Which media query checks the user's reduced-motion preference?
4. When should you call `mm.revert()`?

## Challenge

Create a responsive hero animation with a larger movement on wide screens and a smaller or static movement on narrow screens. Add a `prefers-reduced-motion` condition. Resize across the breakpoint several times and confirm that the page does not accumulate duplicate animations.

## Answers

1. GSAP reverts the animations and ScrollTriggers created by that handler.
2. Shared setup can use boolean condition values to vary only the properties that need to change.
3. `(prefers-reduced-motion: reduce)`.
4. When the component or setup is being removed and its recorded animations should be reverted.

**Challenge example:**

```js
const mm = gsap.matchMedia();
mm.add({
  wide: "(min-width: 800px)",
  reduce: "(prefers-reduced-motion: reduce)"
}, ({ conditions }) => {
  const { wide, reduce } = conditions;
  gsap.from(".hero-title", {
    x: reduce ? 0 : wide ? 50 : 16,
    opacity: reduce ? 1 : 0,
    duration: reduce ? 0 : 0.6
  });
});

// Later, during component cleanup:
// mm.revert();
```

## Further reading

- [GSAP `matchMedia()`](https://gsap.com/docs/v3/GSAP/gsap.matchMedia/)
- [GSAP accessibility guide](https://gsap.com/resources/a11y/)
