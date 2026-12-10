# Chapter 001: Animation and GSAP Fundamentals

## Learning goals

By the end of this chapter, you can explain what an animation changes, describe a tween in plain language, identify the job of a timeline, and make a small element move with GSAP.

## 1. What is an animation?

An animation changes a visual value over time. A box can move from left to right, a heading can fade in, or a card can grow slightly when it is selected. A browser can display each state; animation supplies the in-between states so the change feels continuous.

A useful animation answers three questions:

1. **What changes?** For example, horizontal position, opacity, scale, or color.
2. **How much does it change?** Such as `x: 160` or `opacity: 1`.
3. **How does it change over time?** Such as a one-second duration with a gentle ease.

A good animation helps a person understand a change or focus on an important element. Motion without a purpose can distract, slow a page, or make some people uncomfortable. Keep effects short, clear, and optional when appropriate.

## 2. What is GSAP?

GSAP (GreenSock Animation Platform) is a JavaScript library for creating and controlling animations. You give it a target, values, and timing. GSAP updates those values as time passes. It can animate DOM elements, SVG, and ordinary JavaScript objects. Core concepts include **tweens** and **timelines**.

A **tween** describes one change. Read this sentence as: “For the element with class `box`, animate its horizontal offset to 160 pixels over one second.”

```js
gsap.to(".box", {
  x: 160,
  duration: 1
});
```

The target is `.box`. The destination is `x: 160`. The duration is `1` second. `gsap.to()` starts from the value GSAP finds and moves toward the destination.

## 3. The animation playhead

Imagine a playhead moving from the beginning of an animation to its end. At each moment, GSAP calculates the value for that moment. If an element moves from `x: 0` to `x: 160`, the middle of the animation is around `x: 80` (the exact value depends on easing). The browser does not jump directly from start to finish; it paints many frames.

Duration is measured in seconds. A duration of `0.5` is half a second; `2` is two seconds. Duration does not say how far something moves. It says how long the tween takes.

## 4. A first working example

Add an element to an HTML page and load GSAP in your project before this JavaScript runs. The installation chapter shows package and script options.

```html
<div class="box">Move me</div>
```

```css
.box {
  width: 120px;
  padding: 16px;
  border-radius: 12px;
  background: royalblue;
  color: white;
}
```

```js
gsap.to(".box", {
  x: 180,
  duration: 1.2,
  rotation: 8
});
```

GSAP uses `x` as a convenient translation property. It does not change the element's normal document position like changing its layout margin would. `rotation` rotates the element. GSAP accepts numeric values for these transform shortcuts and handles the transform string for you.

## 5. A timeline groups related tweens

When several changes belong together, place them on a timeline. A timeline is a container with one playhead; it lets you coordinate, pause, reverse, or replay the group as a unit.

```js
const intro = gsap.timeline();

intro
  .from("h1", { y: 24, opacity: 0, duration: 0.6 })
  .from(".box", { x: -40, opacity: 0, duration: 0.5 });
```

By default, the second tween begins after the first finishes. Later chapters explain overlap and timeline positions. For now, remember: a tween describes a change; a timeline organizes multiple changes in time.

## 6. Common beginner mistakes

- **Forgetting to load GSAP:** `gsap is not defined` means the library was not imported or loaded before your code ran.
- **Selecting an element that does not exist:** check spelling and whether your script runs after the HTML element exists.
- **Confusing duration with distance:** `duration: 2` means two seconds, not two pixels.
- **Animating too many properties at once:** begin with one change, check the result, then add another.
- **Expecting the same start state every time:** a `to()` tween uses the current value as its start. Later, `from()` and `fromTo()` will show how to specify starts.

## Exercises

1. In your own words, describe what `gsap.to(".box", { x: 160, duration: 1 })` asks GSAP to do.
2. Change `duration` from `1` to `2`. What changes? What stays the same?
3. Add `opacity: 0.5` to the tween. Which visual property changes?
4. Write one sentence that explains the difference between a tween and a timeline.

## Challenge

Create a small card with a heading and a colored circle. Use one tween to move the circle 100 pixels to the right over 0.8 seconds. Then create a timeline that fades the heading in and moves the circle from the left. Keep the code readable and give each animation a purpose.

## Answers

1. It selects elements matching `.box` and animates their horizontal translation until it reaches 160 pixels, taking one second.
2. The final destination remains the same, but the animation takes longer.
3. Opacity changes; `0.5` is half-opaque.
4. A tween describes an individual property change over time; a timeline groups and coordinates tweens.

**Challenge example:**

```js
gsap.to(".circle", { x: 100, duration: 0.8 });

const intro = gsap.timeline();
intro
  .from("h1", { opacity: 0, y: 12, duration: 0.5 })
  .from(".circle", { x: -40, opacity: 0, duration: 0.6 });
```

Use either the standalone tween or the timeline version for the circle in your finished page; do not run both if you want only one movement.

## Further reading

- [GSAP overview](https://gsap.com/docs/v3/GSAP/)
- [Tween basics](https://gsap.com/docs/v3/GSAP/Tween/)
- [Timeline basics](https://gsap.com/docs/v3/GSAP/Timeline/)
