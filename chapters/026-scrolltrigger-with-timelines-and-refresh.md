# Chapter 026: Combine ScrollTrigger with Timelines and Refresh

## Learning goals

You will attach one ScrollTrigger to a timeline, coordinate several scroll-linked steps, understand refresh, and recalculate positions after layout changes.

## 1. Attach one trigger to a timeline

A timeline can contain several tweens while one ScrollTrigger controls the timeline's progress:

```js
const story = gsap.timeline({
  scrollTrigger: {
    trigger: ".story",
    start: "top 80%",
    end: "bottom 20%",
    scrub: true
  }
});

story
  .to(".story-title", { y: -30, opacity: 0, ease: "none" })
  .from(".story-image", { scale: 0.8, opacity: 0, ease: "none" }, 0.2)
  .from(".story-caption", { y: 20, opacity: 0, ease: "none" });
```

The start and end positions define the scroll interval for the entire sequence. Each child tween occupies part of the timeline's total progress.

## 2. Refresh after layout changes

ScrollTrigger measures positions in the page. If content above a trigger changes height after images load or asynchronous content appears, the stored positions may no longer match the layout. ScrollTrigger refreshes automatically for common events such as resize and page load, but your application may need to request a refresh after a significant layout update.

```js
image.addEventListener("load", () => {
  ScrollTrigger.refresh();
});
```

Call refresh after the layout has changed, not on every animation frame. For multiple images, wait until the relevant layout is stable before refreshing.

## 3. Recalculate animation values on refresh

If the tween's starting or ending values depend on the current layout, use `invalidateOnRefresh: true` on the ScrollTrigger so the animation can recalculate values when a refresh occurs:

```js
gsap.to(".indicator", {
  x: () => window.innerWidth * 0.4,
  scrollTrigger: {
    trigger: ".track",
    start: "top center",
    end: "bottom center",
    scrub: true,
    invalidateOnRefresh: true
  }
});
```

Function-based values and refresh invalidation are useful for responsive measurements. Avoid assuming a hard-coded pixel value fits every viewport.

## 4. Debug measurements systematically

Temporarily enable markers. Confirm the trigger element, start line, end line, and scroll range. If markers are misplaced, check the page's actual layout before adding arbitrary offsets. Remove markers when finished.

## 5. Avoid common refresh problems

- Do not call `ScrollTrigger.refresh()` on every scroll event or in `onUpdate`.
- Wait until images or dynamic content have meaningful dimensions.
- Keep pinned sections in a predictable document flow.
- If a component is removed, clean up its animation and trigger so stale triggers do not remain.
- Re-test after font loading or responsive breakpoints change element heights.

## Exercises

1. Where should the ScrollTrigger configuration go when one trigger controls a whole timeline?
2. What does `ScrollTrigger.refresh()` recalculate?
3. When is `invalidateOnRefresh` useful?
4. Why should you not call `refresh()` every frame?

## Challenge

Make a scroll-linked product story with three steps on one timeline. Add a button that reveals extra text above the story. After the text changes the layout, request a refresh. Use markers while testing, then remove them.

## Answers

1. In the timeline's configuration object passed to `gsap.timeline()`.
2. Trigger positions and related measurements based on the current page layout.
3. When animation values depend on dimensions that may change before a refresh.
4. Recalculating layout measurements continuously is unnecessary and can hurt performance.

**Challenge example:**

```js
const story = gsap.timeline({
  scrollTrigger: {
    trigger: ".story",
    start: "top top",
    end: "+=900",
    scrub: true,
    pin: true,
    markers: true // remove before publishing
  }
});
story.to(".product", { x: 120, rotation: 4, ease: "none" });

document.querySelector(".details-toggle")?.addEventListener("click", () => {
  document.querySelector(".extra-details")?.classList.toggle("is-visible");
  requestAnimationFrame(() => ScrollTrigger.refresh());
});
```

## Further reading

- [ScrollTrigger refresh](https://gsap.com/docs/v3/Plugins/ScrollTrigger/)
- [GSAP Timeline](https://gsap.com/docs/v3/GSAP/Timeline/)
