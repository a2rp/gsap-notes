# Chapter 019: Use Keyframes for Complex Motion

## Learning goals

You will describe a multi-step motion with keyframes, coordinate the keyframes as one tween, and decide when a timeline is easier to read.

## 1. What is a keyframe?

A keyframe describes a state in an animation. A set of keyframes describes several states in order: a ball can move right, rise, and settle. GSAP's `keyframes` option lets one tween express that series.

```js
gsap.to(".ball", {
  keyframes: [
    { x: 100, duration: 0.5 },
    { y: -40, duration: 0.4 },
    { x: 180, y: 0, duration: 0.6 }
  ],
  ease: "power1.inOut"
});
```

Each object describes values for a step. Put the duration for each step in its keyframe object so the timing is explicit. Values not mentioned in a step keep their current value for that keyframe progression.

## 2. Animate several properties along a path of values

Keyframes can also describe a set of values for properties:

```js
gsap.to(".marker", {
  keyframes: {
    x: [0, 80, 160],
    rotation: [0, 12, 0],
    duration: 1.2,
    ease: "power1.inOut"
  }
});
```

This style is concise when properties share a progression. For more control over each stage's duration or when the choreography needs labels and callbacks, use an array of keyframe objects or a timeline.

## 3. Keyframes versus timelines

Both can describe a multi-step animation:

- Use **keyframes** when one target follows a clear sequence of property values.
- Use a **timeline** when multiple targets need coordination, named phases, callbacks, or interactive control.

A timeline can be easier to maintain when the scene has many simultaneous elements. Do not compress complicated choreography into a dense keyframe object just to reduce line count.

## 4. Try keyframes with a visible object

Give the target a clear starting state, then vary one property at a time. This helps you see which keyframe produced an unexpected position. If you repeat a keyframe animation, review the values at the end and beginning so it does not jump unexpectedly.

## Exercises

1. What does one keyframe represent?
2. When is a timeline a better choice than a keyframe sequence?
3. Add a second step to move `.ball` back to `x: 0` after it reaches `x: 100`.
4. Why should you set keyframe durations explicitly in a beginner example?

## Challenge

Animate a notification that first moves up, then moves slightly right while settling, then ends at a stable position. Use an array of keyframe objects, make each duration explicit, and compare it to a timeline version.

## Answers

1. One state or stage in a multi-step animation.
2. When multiple targets, labels, callbacks, or interactive control need coordination.
3. Add `{ x: 0, duration: 0.5 }` after the first keyframe.
4. Explicit durations make the timing easy to understand and adjust.

**Challenge example:**

```js
gsap.to(".notification", {
  keyframes: [
    { y: -20, duration: 0.35 },
    { x: 8, y: 0, duration: 0.25 },
    { x: 0, duration: 0.2 }
  ],
  ease: "power2.out"
});
```

## Further reading

- [GSAP keyframes](https://gsap.com/docs/v3/GSAP/Tween/)
- [GSAP timelines](https://gsap.com/docs/v3/GSAP/Timeline/)
