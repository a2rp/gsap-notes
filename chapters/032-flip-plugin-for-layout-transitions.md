# Chapter 032: Create Layout Transitions with Flip

## Learning goals

You will capture an element's current layout, change the DOM or CSS layout, animate from the old visual state to the new one, and keep layout changes usable without motion.

## 1. What Flip solves

When a class change rearranges elements, they may jump from the old layout to the new one. The Flip plugin records the old visual state, lets the page update, then animates the elements so the change appears continuous. Flip is named for the common **First, Last, Invert, Play** idea.

Import and register it:

```js
import { gsap } from "gsap";
import { Flip } from "gsap/Flip";

gsap.registerPlugin(Flip);
```

## 2. Capture, change, and animate

```js
const cards = gsap.utils.toArray(".card");
const grid = document.querySelector(".card-grid");
const button = document.querySelector(".layout-toggle");

button?.addEventListener("click", () => {
  const state = Flip.getState(cards);       // First: capture current positions
  grid?.classList.toggle("is-list");       // Last: change the layout
  Flip.from(state, {                        // Invert + Play
    duration: 0.55,
    ease: "power1.inOut",
    stagger: 0.04
  });
});
```

The CSS class should define the alternate layout. Flip animates the visual transition after the browser has recalculated the new layout. Keep the state capture immediately before the DOM or class change so it represents the state you want to transition from.

## 3. Animate between containers

Flip can animate elements that move between containers when the state is captured before the DOM move and used afterward. Use stable element references and test the target set carefully. If elements are removed before capture or replaced with entirely new nodes, there may be no matching state for Flip to connect.

## 4. Preserve semantic state

The layout change itself should remain meaningful without animation. Update button labels, `aria-pressed`, or other semantics when the layout mode changes. Motion should show the change, not be the only indicator of whether the view is a grid or list.

## Exercises

1. What does `Flip.getState()` capture?
2. When should the class or DOM layout change happen relative to `Flip.getState()`?
3. What does `Flip.from(state, ...)` animate?
4. Why should a grid/list toggle also update a semantic state?

## Challenge

Build a card collection that switches from a grid to a list. Capture the card state, toggle one CSS class, and animate the transition with a short stagger. Update the toggle button's label or `aria-pressed` value and verify the layout still changes when animations are disabled.

## Answers

1. The current visual layout state of the selected elements.
2. After state capture and before `Flip.from()`.
3. The visual transition from the captured layout to the new layout.
4. Users should be able to understand and operate the control without depending only on visual movement.

**Challenge pattern:**

```js
const cards = gsap.utils.toArray(".card");
const grid = document.querySelector(".card-grid");
const toggle = document.querySelector(".layout-toggle");

toggle?.addEventListener("click", () => {
  const state = Flip.getState(cards);
  const isList = grid?.classList.toggle("is-list") ?? false;
  toggle.setAttribute("aria-pressed", String(isList));
  toggle.textContent = isList ? "Show grid" : "Show list";
  Flip.from(state, { duration: 0.5, stagger: 0.03, ease: "power1.inOut" });
});
```

## Further reading

- [Flip plugin documentation](https://gsap.com/docs/v3/Plugins/Flip/)
- [FLIP animation technique](https://gsap.com/resources/flip/)
