# Chapter 022: Build Your First ScrollTrigger Animation

## Learning goals

You will register ScrollTrigger, connect an animation to an element entering the viewport, configure a basic trigger point, and animate several sections independently.

## 1. What ScrollTrigger does

ScrollTrigger is a GSAP plugin that connects a tween or timeline to page scrolling. It can start or control animations as an element reaches points in the viewport. It is separate from the core, so import and register it first in a module-based project.

```js
import { gsap } from "gsap";
import { ScrollTrigger } from "gsap/ScrollTrigger";

gsap.registerPlugin(ScrollTrigger);
```

## 2. Make one reveal animation

```js
gsap.from(".feature", {
  y: 32,
  opacity: 0,
  duration: 0.7,
  ease: "power2.out",
  scrollTrigger: {
    trigger: ".feature",
    start: "top 85%",
    once: true
  }
});
```

The `trigger` identifies the element whose position ScrollTrigger watches. `start: "top 85%"` means the top of the trigger element reaches a point 85% down the viewport. `once: true` is useful for a simple reveal that should not reset on every scroll back and forth.

## 3. Give the page enough scroll space

A short page may not scroll far enough to reach a trigger position. Add real content or sections to test scroll behavior. Do not add large empty spaces to a production page merely to make an animation work; use a realistic layout and check the trigger's start and end positions.

## 4. Animate multiple sections separately

If each section should reveal when it enters, create a trigger for each actual section element:

```js
gsap.utils.toArray(".reveal").forEach((element) => {
  gsap.from(element, {
    y: 24,
    opacity: 0,
    duration: 0.6,
    scrollTrigger: {
      trigger: element,
      start: "top 88%",
      once: true
    }
  });
});
```

Passing `element` makes each tween use its own section as its trigger. Avoid using one selector string for all targets if that string would always resolve to the same first element.

## 5. Keep content understandable without motion

A scroll reveal should decorate content that is already in the document. Essential text and controls should remain available if JavaScript fails or motion is disabled. Later chapters cover scrub, pinning, responsive conditions, and reduced-motion preferences.

## Troubleshooting

- Check that ScrollTrigger was imported and registered.
- Confirm the trigger element exists and has visible height.
- Make sure the page can scroll through the intended region.
- Check whether the starting CSS hides the content even before JavaScript runs.
- Temporarily add `markers: true` while debugging, then remove it before publishing.

## Exercises

1. What does the `trigger` option identify?
2. What does `start: "top 85%"` describe?
3. Why is a separate trigger needed for each independently revealed section?
4. What does `once: true` do for a reveal pattern?

## Challenge

Create three content sections. Register ScrollTrigger and reveal each section as its own top edge approaches the lower part of the viewport. Add temporary markers to inspect the start positions, then remove the markers. Verify the text is still present in the HTML when animation is not running.

## Answers

1. The element whose position ScrollTrigger watches.
2. The trigger element's top reaches a point 85% down the viewport.
3. So each section starts its own animation when that section reaches its trigger point.
4. The animation triggers once instead of resetting each time the user scrolls back through it.

**Challenge example:**

```js
gsap.utils.toArray(".section").forEach((section) => {
  gsap.from(section, {
    y: 28,
    opacity: 0,
    duration: 0.65,
    scrollTrigger: {
      trigger: section,
      start: "top 88%",
      once: true,
      markers: true // remove after testing
    }
  });
});
```

## Further reading

- [ScrollTrigger documentation](https://gsap.com/docs/v3/Plugins/ScrollTrigger/)
- [GSAP installation](https://gsap.com/docs/v3/Installation/)
