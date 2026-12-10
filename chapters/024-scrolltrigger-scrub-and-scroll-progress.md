# Chapter 024: Use Scrub and Scroll Progress

## Learning goals

You will connect a tween's progress to scrolling, choose between immediate and smoothed scrubbing, and use the scroll distance to control the pacing of a scene.

## 1. What `scrub` means

With `scrub: true`, the animation playhead follows the scroll position between the trigger's start and end. Scrolling forward moves the animation forward; scrolling backward rewinds it.

```js
gsap.to(".bar", {
  scaleX: 1,
  transformOrigin: "left center",
  ease: "none",
  scrollTrigger: {
    trigger: ".progress-section",
    start: "top top",
    end: "bottom bottom",
    scrub: true
  }
});
```

The end point defines the scroll distance available for the full animation. A longer distance makes the same tween progress more gradually as the user scrolls.

## 2. Add smoothing

A numeric scrub value adds a catch-up time in seconds:

```js
scrollTrigger: {
  trigger: ".scene",
  start: "top top",
  end: "+=800",
  scrub: 0.8
}
```

The playhead takes roughly the chosen amount of time to catch up to the scroll position. This can feel smoother, but the visual response is no longer perfectly immediate. Test with a mouse wheel, trackpad, keyboard, and touch scrolling.

## 3. Use a timeline for a scroll scene

Attach the ScrollTrigger to a timeline to coordinate multiple steps:

```js
const scene = gsap.timeline({
  scrollTrigger: {
    trigger: ".scene",
    start: "top top",
    end: "+=1200",
    scrub: true
  }
});

scene
  .to(".scene-title", { y: -80, opacity: 0, ease: "none" })
  .from(".scene-image", { scale: 0.8, opacity: 0, ease: "none" }, 0.2);
```

The timeline's total progress is mapped across the configured scroll distance. Use clear positions and avoid adding a separate scrub trigger to every child unless you need independent behavior.

## 4. Scrub versus toggle actions

A scrubbed animation is controlled continuously by scroll progress. A non-scrubbed trigger starts or changes playback when a boundary is crossed. They answer different questions: “Where should the playhead be right now?” versus “What should happen when this point is crossed?” Choose the model that best supports the content.

## 5. Design for different scroll conditions

A scroll-linked effect should not make reading depend on exact scroll timing. Keep the scroll range manageable, avoid unexpectedly long pinned sequences, and provide a static or reduced-motion alternative where appropriate. Later chapters cover pinning and responsive motion.

## Exercises

1. What happens when a scrubbed user scrolls backward?
2. What does `scrub: 0.8` add compared with `scrub: true`?
3. Which setting controls how much scroll distance the animation uses?
4. Why might `ease: "none"` be useful for a directly scroll-linked tween?

## Challenge

Build a reading progress bar whose width follows the scroll position through an article. Use a dedicated article trigger and a reasonable end point. Test forward and backward scrolling and confirm the bar tracks both directions.

## Answers

1. The animation playhead moves backward with the scroll position.
2. It smooths the playhead's catch-up over roughly 0.8 seconds.
3. The ScrollTrigger `start` and `end` positions define the scroll interval.
4. Linear easing keeps animation progress proportional to scroll progress.

**Challenge example:**

```js
gsap.to(".reading-progress", {
  scaleX: 1,
  transformOrigin: "left center",
  ease: "none",
  scrollTrigger: {
    trigger: ".article",
    start: "top top",
    end: "bottom bottom",
    scrub: true
  }
});
```

## Further reading

- [ScrollTrigger documentation](https://gsap.com/docs/v3/Plugins/ScrollTrigger/)
- [ScrollTrigger animation demos](https://gsap.com/resources/st-demos/)
