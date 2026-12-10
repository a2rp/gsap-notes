# Chapter 031: Animate Along a Path with MotionPathPlugin

## Learning goals

You will register MotionPathPlugin, place an element along an SVG path, align it to the route, and tune the animation's duration and direction.

## 1. What MotionPathPlugin does

MotionPathPlugin moves a target through points along a path. A path can be an SVG `<path>` or a set of coordinate values. This is useful for a plane following a route, a pointer tracing a diagram, or a decorative object moving along a curved line.

Import and register the plugin in a module project:

```js
import { gsap } from "gsap";
import { MotionPathPlugin } from "gsap/MotionPathPlugin";

gsap.registerPlugin(MotionPathPlugin);
```

## 2. Follow an SVG path

Create a visible route and a moving target:

```html
<svg viewBox="0 0 500 220" aria-label="A curved route">
  <path id="route" d="M 30 180 C 150 10, 330 10, 470 180" fill="none" stroke="gray" />
  <circle class="traveler" cx="0" cy="0" r="10" fill="tomato" />
</svg>
```

```js
gsap.to(".traveler", {
  duration: 3,
  ease: "none",
  motionPath: {
    path: "#route",
    align: "#route",
    autoRotate: true
  }
});
```

`path` identifies the route. `align` aligns the target to that route. `autoRotate` turns the target to follow the path's direction. The SVG coordinates, viewBox, and target size affect the result, so begin with a visible path and a small target.

## 3. Tune the path movement

- Use `ease: "none"` for a steady rate along the route.
- Use another ease when the traveler should accelerate or slow down.
- Use a duration that lets the viewer understand the path without waiting too long.
- Remove `autoRotate` when the target should keep a fixed orientation.

MotionPathPlugin has options for aligning, orienting, and defining routes. Learn the basic path example first, then use the official guide for advanced alignment and coordinate data.

## 4. Keep motion purposeful

A route can be meaningful in a diagram or story, but a looping decorative path may distract from nearby text. Provide a still version of the illustration and avoid making essential content depend on watching a moving target.

## Exercises

1. Which plugin adds path-following motion?
2. What does `align: "#route"` do in the example?
3. What does `autoRotate: true` change?
4. Which ease gives steady progress along a path?

## Challenge

Draw a curved route in SVG and animate a small icon from start to end. Try the animation with and without `autoRotate`. Make the route visible during development, then decide whether it should remain visible in the final design.

## Answers

1. MotionPathPlugin.
2. It aligns the target with the selected path.
3. It rotates the target to follow the direction of travel.
4. `"none"`.

## Further reading

- [MotionPathPlugin documentation](https://gsap.com/docs/v3/Plugins/MotionPathPlugin/)
- [SVG path reference](https://developer.mozilla.org/en-US/docs/Web/SVG/Element/path)
