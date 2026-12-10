# Chapter 007: Use `gsap.from()`, `fromTo()`, and `set()`

## Learning goals

You will choose between animating toward a value, animating from a value, defining both ends explicitly, and applying a value immediately without a visible transition.

## 1. `gsap.from()` starts at the value you provide

Use `from()` when the page should appear to begin at a temporary starting state and travel toward its current state.

```js
gsap.from(".title", {
  y: 24,
  opacity: 0,
  duration: 0.7,
  ease: "power2.out"
});
```

The title starts lower and transparent, then moves to its normal position and current opacity. This is useful for simple entrances. The element's final state should still make sense if animation is disabled or never runs.

`from()` may render its starting values immediately when the tween is created. That can change the element before a delay ends. When coordinating more complex sequences, use a timeline and understand when its child tweens render; a later chapter covers timeline positions and this behavior.

## 2. `gsap.fromTo()` defines both ends

Use `fromTo()` when you need a predictable start and destination, rather than asking GSAP to read the current starting value.

```js
gsap.fromTo(
  ".badge",
  { x: -30, opacity: 0 },
  { x: 0, opacity: 1, duration: 0.5, ease: "power2.out" }
);
```

The first object contains starting property values. The second object contains destination values and tween settings such as `duration` and `ease`. Keep timing settings in the second object.

By default, a `fromTo()` tween can apply its starting values immediately when it is created. If it is inside a sequence and should wait until its scheduled start, consider `immediateRender: false` in the destination/settings object:

```js
gsap.fromTo(
  ".badge",
  { opacity: 0 },
  { opacity: 1, duration: 0.4, delay: 1, immediateRender: false }
);
```

Use this option deliberately: immediate starting values are often exactly what an entrance needs.

## 3. `gsap.set()` applies values immediately

`gsap.set()` is for changing properties without a visible transition:

```js
gsap.set(".panel", { x: 0, opacity: 1 });
```

It is useful for preparing a state before a later animation or resetting a target. If you want to watch values interpolate, use `to()`, `from()`, or `fromTo()` instead.

## 4. Choose the method that answers your question

| Need | Method | What it means |
| --- | --- | --- |
| Move from current state to a destination | `gsap.to()` | “Go to these values.” |
| Start at temporary values and end at current state | `gsap.from()` | “Come from these values.” |
| Specify a start and a destination | `gsap.fromTo()` | “Go from exactly here to exactly there.” |
| Set values without animation | `gsap.set()` | “Use these values now.” |

## 5. Avoid hidden starting-state surprises

If your page flashes at the final style before a `from()` animation runs, check when the script executes, the initial CSS, and whether JavaScript is loaded after the element. If the content should be visible without JavaScript, keep a sensible visible baseline in CSS and use a deliberate enhancement strategy rather than hiding essential content indefinitely.

## Exercises

1. Which method should you use when you know only the destination?
2. Which method lets you specify both start and end values?
3. What does `gsap.set(".box", { x: 20 })` do?
4. In a `fromTo()` call, where do `duration` and `ease` belong?
5. What setting can prevent a `fromTo()` start state from rendering immediately?

## Challenge

Create an element that begins at its normal page position. Use `from()` for a short entrance. Then use `set()` to place a second element at `x: 0` and a `to()` tween to move it 80 pixels. Explain why the two motions use different methods.

## Answers

1. `gsap.to()`.
2. `gsap.fromTo()`.
3. It immediately sets the element's horizontal translation to 20 pixels; there is no visible transition over time.
4. In the second object, which contains the destination and tween settings.
5. Set `immediateRender: false` in the tween settings when that delayed scheduled start is desired.

**Challenge example:**

```js
gsap.from(".headline", { y: 18, opacity: 0, duration: 0.5 });
gsap.set(".marker", { x: 0 });
gsap.to(".marker", { x: 80, duration: 0.6 });
```

## Further reading

- [GSAP `from()`](https://gsap.com/docs/v3/GSAP/gsap.from/)
- [GSAP `fromTo()`](https://gsap.com/docs/v3/GSAP/gsap.fromTo/)
- [GSAP `set()`](https://gsap.com/docs/v3/GSAP/gsap.set/)
