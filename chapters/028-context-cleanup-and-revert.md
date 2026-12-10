# Chapter 028: Manage Animation Context, Cleanup, and Revert

## Learning goals

You will collect related animations, scope selectors to a component, revert styles during cleanup, and safely include animations created later by an event handler.

## 1. Why cleanup matters

A page component can be removed while its animation or ScrollTrigger still exists. Stale animations may affect new elements, duplicate after a remount, or continue using resources. `gsap.context()` groups the GSAP work created in a function so it can be reverted together.

```js
const root = document.querySelector(".hero");
const context = gsap.context(() => {
  gsap.from(".title", { y: 20, opacity: 0, duration: 0.5 });
  gsap.from(".art", { scale: 0.9, opacity: 0, duration: 0.6 });
}, root);
```

The optional `root` scopes selector text to that element's descendants. A `.title` elsewhere on the page will not be selected by this context.

## 2. Revert during component cleanup

When the component is removed, call `context.revert()`:

```js
function mountHero(root) {
  const context = gsap.context(() => {
    gsap.from(".title", { y: 20, opacity: 0, duration: 0.5 });
  }, root);

  return () => context.revert();
}
```

Reverting restores the target styles to their pre-animation state and cleans up GSAP animations and ScrollTriggers recorded by the context. A context is for scoping and cleanup; use a timeline when you need to control playback.

## 3. Include later event-driven animations

Animations created inside the context callback are recorded automatically. An event handler runs later, so add a named method to the context to record animations created by that handler:

```js
const root = document.querySelector(".hero");
const button = root.querySelector("button");
let context;

context = gsap.context((self) => {
  gsap.from(".title", { y: 20, opacity: 0, duration: 0.5 });
  self.add("onButtonClick", () => {
    gsap.to(".art", { rotation: 8, duration: 0.3 });
  });
}, root);

const handleClick = () => context.onButtonClick();
button.addEventListener("click", handleClick);

function cleanup() {
  button.removeEventListener("click", handleClick);
  context.revert();
}
```

The context records the later tween. You must still remove browser event listeners you created; reverting a GSAP context does not remove arbitrary DOM listeners.

## 4. Match the cleanup boundary to the component

Create a context when the component mounts, scope it to that component, and revert it when the component unmounts. In React, the `useGSAP()` hook wraps these patterns; see the next chapter. For media-query-specific setups, `gsap.matchMedia()` already uses a context internally, so adding another context around it is usually redundant.

## 5. Common cleanup mistakes

- Creating animations during render instead of a lifecycle or event setup.
- Using global selectors that can animate a different instance of the same component.
- Forgetting to remove custom event listeners.
- Using `kill()` when you intended to restore the original visual state; `revert()` is the cleanup method for a context.

## Exercises

1. What are the two main benefits of `gsap.context()`?
2. What does `context.revert()` do?
3. Are DOM event listeners automatically removed by context reversion?
4. Which API is intended for controlling an animation's playhead?

## Challenge

Write a `mountCard(root)` function that animates a card's heading and image, adds a click handler that creates another animation through `context.add()`, and returns a cleanup function. Make sure the returned function removes the listener and reverts the context.

## Answers

1. It collects GSAP animations/ScrollTriggers for cleanup and can scope selector text to a component.
2. It reverts recorded GSAP changes and cleans up the animations and triggers.
3. No. Remove custom listeners explicitly.
4. A tween or timeline, not the context.

**Challenge pattern:**

```js
function mountCard(root) {
  const button = root.querySelector("button");
  let context;
  context = gsap.context((self) => {
    gsap.from(".title", { y: 16, opacity: 0, duration: 0.45 });
    self.add("onClick", () => gsap.to(".image", { scale: 1.05, duration: 0.25 }));
  }, root);
  const onClick = () => context.onClick();
  button.addEventListener("click", onClick);
  return () => {
    button.removeEventListener("click", onClick);
    context.revert();
  };
}
```

## Further reading

- [GSAP `context()`](https://gsap.com/docs/v3/GSAP/gsap.context/)
- [GSAP `matchMedia()`](https://gsap.com/docs/v3/GSAP/gsap.matchMedia/)
