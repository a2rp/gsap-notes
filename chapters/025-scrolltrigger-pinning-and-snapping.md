# Chapter 025: Pin and Snap Sections with ScrollTrigger

## Learning goals

You will pin an element during a scroll interval, understand pin spacing, add snap points, and recognize layout situations that can break pinning.

## 1. Pin a section during scrolling

Pinning keeps a trigger or another element visually fixed for part of a scroll sequence:

```js
gsap.to(".scene-content", {
  x: -300,
  ease: "none",
  scrollTrigger: {
    trigger: ".scene",
    start: "top top",
    end: "+=900",
    pin: true,
    scrub: true
  }
});
```

The scene stays pinned while the page scrolls through the configured distance. The `end` value determines how long that pinned interval lasts. A larger range gives the user more time to move through the animation.

## 2. Understand pin spacing

ScrollTrigger normally adds spacing so the document has room for the pinned section's scroll interval. This helps later content continue after the pin. The layout can become confusing when pinning inside transformed ancestors, nested pins, or elements with unusual positioning. Start with a simple document flow and add complexity only after the basic pin works.

Do not set `pinSpacing: false` unless you have designed the surrounding layout to handle the missing space. Otherwise the following content may slide under or overlap the pinned scene.

## 3. Add snap points

Snapping moves the scroll-linked animation toward a defined progress point after the user stops scrolling:

```js
scrollTrigger: {
  trigger: ".story",
  start: "top top",
  end: "+=1200",
  pin: true,
  scrub: 0.6,
  snap: 1 / 3
}
```

A numeric snap value can describe regular progress increments. For three equal panels, `1 / 3` creates steps of one third of the animation's progress. ScrollTrigger also supports richer snap configuration; consult the docs for directional behavior, delays, and custom snap functions.

Snapping can take control away from the user if it is too aggressive. Use it only when sections have a clear step-by-step relationship and test keyboard, touch, and trackpad scrolling.

## 4. Build a pinned timeline

A timeline can animate several panels while its trigger is pinned:

```js
const panels = gsap.utils.toArray(".panel");
const story = gsap.timeline({
  scrollTrigger: {
    trigger: ".story",
    start: "top top",
    end: `+=${panels.length * 700}`,
    pin: true,
    scrub: 0.5,
    snap: 1 / (panels.length - 1)
  }
});

story.to(panels, { xPercent: -100 * (panels.length - 1), ease: "none" });
```

This pattern needs a horizontally arranged panel layout and enough scroll distance. The end expression is illustrative; calculate it for your actual design and account for small screens.

## 5. Accessibility and responsive behavior

Long pinned scenes can be disorienting and difficult on small screens. Provide a simpler layout or disable the pin for narrow viewports or reduced-motion preferences. Do not make essential content reachable only through a long animated sequence.

## Exercises

1. What does `pin: true` do during the configured scroll interval?
2. What is the purpose of pin spacing?
3. What does `snap: 1 / 3` represent in a progress-based animation?
4. Why can snapping feel frustrating if it is too aggressive?

## Challenge

Create a short three-panel story with a pinned wrapper and scrubbed movement. Add snap points, then test on a narrow viewport. Provide a normal stacked layout when the pinned animation does not fit.

## Answers

1. It keeps the pinned element fixed while the page scrolls through that interval.
2. It reserves document space so following content appears after the pin rather than overlapping it.
3. Progress increments of one third.
4. It can pull the user's scroll position away from where they intended to stop.

## Further reading

- [ScrollTrigger pin and snap options](https://gsap.com/docs/v3/Plugins/ScrollTrigger/)
- [ScrollTrigger demos](https://gsap.com/resources/st-demos/)
