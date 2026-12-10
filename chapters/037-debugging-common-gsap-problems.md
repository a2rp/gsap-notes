# Chapter 037: Debug Common GSAP Problems

## Learning goals

You will check library loading, target selection, timing, plugin registration, conflicting tweens, and ScrollTrigger positions using a repeatable debugging process.

## 1. Start with the browser console

Read the first error, not only the last symptom. Common messages point to different causes:

- `gsap is not defined`: the import or script load failed, or the code ran before GSAP loaded.
- `Failed to resolve import`: the package may not be installed in this project or the import path may be wrong.
- A plugin property has no effect: confirm its plugin is loaded and registered.
- No visible change and no error: confirm the target exists and the starting and ending values differ.

## 2. Check the target

Test the selector before changing the tween:

```js
console.log(document.querySelectorAll(".box").length);
console.log(document.querySelector(".box"));
```

A count of zero means the selector did not match. Check class spelling, capitalization, script timing, and whether the component has rendered. In a framework, use a ref or a scoped context instead of a global selector when multiple components share the same class.

## 3. Check the tween and current values

Try one target and one property:

```js
gsap.to(".box", { x: 100, duration: 1 });
console.log(gsap.getProperty(".box", "x"));
console.log(gsap.isTweening(".box"));
```

If the value is already at the destination, `to()` may have nothing visible to do. Use `fromTo()` when you need to define both ends. Check whether CSS or another tween is changing the same property.

## 4. Debug plugin and ScrollTrigger setup

Verify that the plugin is imported and registered before creating animations that use it. For a ScrollTrigger issue, temporarily turn on markers and check the trigger, start, and end positions. Confirm the page can scroll and the trigger has layout dimensions. Remove markers afterward.

If layout changes after an image or font loads, refresh ScrollTrigger after the page's geometry is stable. Do not call refresh on every scroll event.

## 5. Isolate the problem

1. Confirm the page and library load.
2. Confirm one target exists.
3. Animate one property with a simple tween.
4. Add timing, ease, and more properties one at a time.
5. Add plugins or framework lifecycle only after the core case works.
6. Test cleanup, resize, and reverse scrolling after the basic behavior is correct.

This method narrows the cause instead of changing many settings at once.

## Exercises

1. What does a selector count of zero tell you?
2. What should you check if `ScrollTrigger` appears to do nothing?
3. Why can a `to()` tween have no visible effect when it is created?
4. What should you do with `markers: true` before publishing?

## Challenge

Fix this example: the selector uses `.card` but the HTML class is `feature-card`; the code uses ScrollTrigger without importing it; and the page has no scrollable content. Correct the selector, register the plugin, and make a realistic test page with enough content to reach the trigger.

## Answers

1. No element currently matches that selector.
2. Check import/registration, trigger element, scroll range, page height, and start/end markers.
3. The target might already be at the requested destination, or another rule/tween may control it.
4. Remove them; they are a development aid.

**Corrected structure:**

```js
import { gsap } from "gsap";
import { ScrollTrigger } from "gsap/ScrollTrigger";
gsap.registerPlugin(ScrollTrigger);

gsap.from(".feature-card", {
  y: 24,
  opacity: 0,
  duration: 0.5,
  scrollTrigger: {
    trigger: ".feature-card",
    start: "top 85%"
  }
});
```

## Further reading

- [Common GSAP mistakes](https://gsap.com/resources/mistakes/)
- [ScrollTrigger documentation](https://gsap.com/docs/v3/Plugins/ScrollTrigger/)
- [GSAP `getProperty()`](https://gsap.com/docs/v3/GSAP/gsap.getProperty/)
