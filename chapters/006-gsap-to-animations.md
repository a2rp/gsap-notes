# Chapter 006: Create Animations with `gsap.to()`

## Learning goals

You will use `gsap.to()` to animate toward destination values, work with starting values already present on the page, and connect a simple interaction to a tween.

## 1. What `to()` means

`gsap.to(target, vars)` means: find the target's current values and animate the properties you provide toward the new values.

```js
gsap.to(".box", {
  x: 240,
  opacity: 1,
  duration: 0.8
});
```

If the box currently has `x: 0` and `opacity: 0`, it moves toward `x: 240` and opacity `1`. `to()` does not require you to write a starting value in JavaScript. GSAP reads the current value from the target when it creates the tween.

## 2. Give the page a sensible starting state

A `to()` tween is easiest to understand when the page already has the starting style:

```css
.box {
  opacity: 0.4;
  transform: translateX(0);
}
```

```js
gsap.to(".box", {
  x: 120,
  opacity: 1,
  duration: 0.6,
  ease: "power2.out"
});
```

Now the page says where the box begins, and the tween says where it should go. If the current page style changes, the next `to()` tween will use that new current value.

## 3. Animate multiple destinations together

One tween can move, rotate, and fade a target at the same time:

```js
gsap.to(".card", {
  x: 24,
  rotation: 2,
  scale: 1.02,
  duration: 0.25,
  ease: "power1.out"
});
```

All listed values start together and share the same duration and ease. A small hover lift can provide feedback, but do not rely on motion alone to indicate an important state; also change text, color, or another clear cue.

## 4. Start a tween from a user action

A click handler can create a tween when the user requests an effect:

```js
const button = document.querySelector("button");
const panel = document.querySelector(".panel");

button?.addEventListener("click", () => {
  gsap.to(panel, {
    x: 180,
    duration: 0.5,
    ease: "power2.out"
  });
});
```

The optional chaining (`?.`) means “add this listener only if a button exists.” Inside the handler, `gsap.to()` starts from the panel's current value. Clicking again while it is already at the destination may produce little visible movement because it has nowhere new to go.

To make a panel move back and forth, keep a state variable or use a controllable timeline. Later chapters cover playback controls. Avoid creating competing tweens for the same property on every pointer event; reuse or control an animation when an interaction needs repeated direction changes.

## 5. Values, units, and layout

GSAP transform shortcuts such as `x` and `y` are convenient for motion. They generally do not move other layout elements around, unlike changing margins or dimensions. For CSS properties such as `width`, `left`, or font size, make sure the start and end values can be interpolated. Prefer transform and opacity for common movement and fades because they are often efficient to render.

## Common mistakes

- Setting a final value in CSS and then expecting `to()` to move away from it: `to()` moves toward the supplied value.
- Forgetting that `to()` reads the current value at the moment the tween is created.
- Recreating tweens continuously in an event like `mousemove` without controlling or cleaning them up.
- Choosing a target selector that matches nothing.

## Exercises

1. What starting value does a `to()` tween use if you do not provide one?
2. Change the example so `.box` moves to `x: 80` in `0.4` seconds.
3. Add a rotation of 15 degrees to an existing `.card` tween.
4. Why may a second click on the same “move to x: 180” action not visibly move the panel again?

## Challenge

Build a button that moves a card to `x: 120` and fades it to `opacity: 0.6` when clicked. Set the initial style in CSS. Add a visible text label that explains the action so the interaction is understandable without guessing.

## Answers

1. GSAP reads the current value from the target when it creates the tween.
2. Use `gsap.to(".box", { x: 80, duration: 0.4 });`.
3. Add `rotation: 15` inside the tween configuration object.
4. The first tween may already have reached `x: 180`; a new `to()` tween starts at that current value and targets the same value.

**Challenge example:**

```css
.card { opacity: 1; transform: translateX(0); }
```

```js
document.querySelector("button")?.addEventListener("click", () => {
  gsap.to(".card", { x: 120, opacity: 0.6, duration: 0.5 });
});
```

## Further reading

- [GSAP `to()` method](https://gsap.com/docs/v3/GSAP/gsap.to/)
- [Tween basics](https://gsap.com/docs/v3/GSAP/Tween/)
