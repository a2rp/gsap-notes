# Chapter 013: Control Timing with the Position Parameter

## Learning goals

You will place a tween at the end of a timeline, overlap it with another tween, add a pause, and position work relative to a label.

## 1. The default position

When you add a tween without a position, it starts at the end of the previous animation:

```js
const tl = gsap.timeline();
tl.to(".one", { x: 80, duration: 1 });
tl.to(".two", { x: 80, duration: 1 });
```

The second tween waits for the first to finish. The third argument of a timeline's `.to()`, `.from()`, and `.fromTo()` methods is the position parameter.

## 2. Overlap with relative positions

Use `"-=0.3"` to start a tween 0.3 seconds before the current end. Use `"+=0.3"` to leave a 0.3-second gap after the current end.

```js
const tl = gsap.timeline();
tl.to(".panel", { x: 100, duration: 1 });
tl.to(".title", { opacity: 1, duration: 0.5 }, "-=0.3");
```

Here, the title begins before the panel's movement ends, so the two effects overlap.

## 3. Place work relative to the most recent tween

The special strings `"<"` and `">"` refer to the start and end of the most recently added animation:

```js
const tl = gsap.timeline();
tl.to(".panel", { x: 100, duration: 1 });
tl.to(".icon", { rotation: 90, duration: 0.5 }, "<"); // start together
```

Using `"<"` is a clear way to start two actions together. A small offset can be appended, such as `"<0.2"`, to start shortly after the previous animation began. Use a timeline label when you want a meaningful named point rather than a relative timing expression.

## 4. Add and use labels

A label names a time in the timeline. Labels are introduced in the next chapter; here is the basic use:

```js
const tl = gsap.timeline();
tl.addLabel("details");
tl.to(".title", { opacity: 1, duration: 0.5 });
tl.to(".copy", { y: 0, duration: 0.5 }, "details");
```

A label can help multiple tweens share a clear starting point. If you reference a label name that does not yet exist, GSAP can add it at the end, so check spelling carefully when debugging a sequence.

## 5. Choose readable timing

Position strings are powerful, but dense timeline expressions are hard to review. Use comments or labels to explain important overlaps. A good timeline should make the intended order understandable without mental arithmetic.

## Exercises

1. What happens when you omit the position parameter?
2. What does `"-=0.25"` mean?
3. Which position string starts a tween at the beginning of the most recently added tween?
4. When might a label be clearer than a numeric offset?

## Challenge

Make a two-part hero animation where the headline begins first and the subtitle starts 0.25 seconds before the headline finishes. Add a button at the end. Use a relative position for the overlap and leave a short pause before the button.

## Answers

1. The tween starts at the end of the previous animation in the timeline.
2. It starts 0.25 seconds before the current timeline end.
3. `"<"`.
4. When several actions should align around a named moment such as `"details"` or `"cta"`.

**Challenge example:**

```js
const hero = gsap.timeline();
hero
  .from(".hero-title", { y: 24, opacity: 0, duration: 0.7 })
  .from(".hero-copy", { y: 16, opacity: 0, duration: 0.5 }, "-=0.25")
  .from(".hero-button", { scale: 0.95, opacity: 0, duration: 0.35 }, "+=0.1");
```

## Further reading

- [Timeline position parameter](https://gsap.com/docs/v3/GSAP/Timeline/)
- [Timeline `to()` method](https://gsap.com/docs/v3/GSAP/Timeline/to())
