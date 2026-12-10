# Chapter 030: Build Interactions with Draggable and Observer

## Learning goals

You will create a bounded draggable element, observe wheel or touch direction, clean up both plugins, and plan a keyboard-accessible alternative.

## 1. Draggable moves an element from pointer input

Import and register the plugin:

```js
import { gsap } from "gsap";
import { Draggable } from "gsap/Draggable";

gsap.registerPlugin(Draggable);
```

Make a card draggable on one axis and keep it inside a container:

```js
const [drag] = Draggable.create(".card", {
  type: "x",
  bounds: ".track",
  onDragEnd() {
    console.log("Card released at", this.x);
  }
});
```

`Draggable.create()` returns an array of Draggable instances, one for each target. `type: "x"` moves horizontally; `"y"` moves vertically; `"x,y"` allows both. `bounds` can be an element or selector.

## 2. Observer unifies input signals

Observer listens for wheel, touch, scroll, or pointer activity and calls directional callbacks:

```js
import { Observer } from "gsap/Observer";
gsap.registerPlugin(Observer);

const observer = Observer.create({
  target: ".story",
  type: "wheel,touch",
  onUp: () => console.log("User moved up"),
  onDown: () => console.log("User moved down")
});
```

Use Observer when the interaction needs direction or gesture information across input types. If you only need ordinary page scrolling, use the browser's normal scrolling and ScrollTrigger instead of taking over wheel behavior.

## 3. Provide another way to use the interaction

A draggable-only control may be difficult for keyboard users or people who cannot drag precisely. Add buttons, arrow-key support, a range input, or another equivalent control. Keep focus visible and announce important state changes. Test with keyboard and touch, not only a mouse.

## 4. Clean up plugin instances

When a component is removed, kill its Draggable and Observer instances:

```js
drag.kill();
observer.kill();
```

If `Draggable.create()` created several instances, call `.kill()` on each. In React, use the `useGSAP()` cleanup pattern from the previous chapter.

## 5. Avoid confusing gestures

Do not block normal vertical page scroll just to support a horizontal drag. Use an axis-specific `type`, appropriate touch behavior, and clear visual affordances. Observer's callbacks may fire repeatedly while input continues, so keep handler work light.

## Exercises

1. What does `type: "x"` allow a Draggable target to do?
2. What does `bounds` control?
3. Which plugin listens to wheel, touch, and pointer input signals?
4. Name one alternative to dragging that can help keyboard users.
5. How do you clean up an Observer instance?

## Challenge

Create a horizontal card inside a track with bounded dragging. Add left and right buttons that move it to known positions so the same interaction works without dragging. Add an Observer demo that logs swipe direction inside a separate area, and remove both plugin instances during cleanup.

## Answers

1. Move horizontally along its x transform.
2. The region or coordinate limits within which the target may move.
3. Observer.
4. Arrow-key controls, buttons, or a range input.
5. Call `.kill()` on the instance.

**Challenge setup example:**

```js
import { Draggable } from "gsap/Draggable";
import { Observer } from "gsap/Observer";
gsap.registerPlugin(Draggable, Observer);

const [drag] = Draggable.create(".card", { type: "x", bounds: ".track" });
const observer = Observer.create({
  target: ".gesture-area",
  type: "wheel,touch",
  onUp: () => console.log("up"),
  onDown: () => console.log("down")
});

// In the component cleanup:
// drag.kill();
// observer.kill();
```

## Further reading

- [Draggable documentation](https://gsap.com/docs/v3/Plugins/Draggable/)
- [Observer documentation](https://gsap.com/docs/v3/Plugins/Observer/)
