# Chapter 010: Delay, Repeat, Yoyo, and Time Scale

## Learning goals

You will control when a tween starts, repeat it a chosen number of times, play it back and forth, add pauses between repeats, and change playback speed.

## 1. Delay the first play

`delay` is a pause before a tween begins. It is measured in seconds:

```js
gsap.to(".notice", {
  y: 0,
  duration: 0.5,
  delay: 0.4
});
```

The tween waits 0.4 seconds, then runs for 0.5 seconds. A delay is useful when a visual sequence needs a deliberate pause, but avoid using many unrelated delays to coordinate a complex scene. Timelines are easier to manage for sequencing.

## 2. Repeat an animation

`repeat` counts additional plays after the first play. Thus `repeat: 2` means three total plays. Use `repeat: -1` for an endless loop:

```js
gsap.to(".dot", {
  x: 100,
  duration: 0.6,
  repeat: 2,
  repeatDelay: 0.25
});
```

`repeatDelay` is a pause between plays. It does not replace the initial `delay`.

## 3. Use yoyo for back-and-forth motion

With `yoyo: true`, each repeat alternates direction:

```js
gsap.to(".dot", {
  x: 100,
  duration: 0.8,
  repeat: 3,
  yoyo: true
});
```

The dot goes to the destination, returns, and continues alternating for the configured repeats. A yoyo tween needs repeats to travel backward; `yoyo: true` alone does not create an endless loop. Combine it with `repeat: -1` for continuous motion, and stop the animation when it is no longer needed.

## 4. Change playback speed

Keep a reference to the tween and use its `timeScale()` method. A value above 1 plays faster; a value between 0 and 1 plays slower.

```js
const pulse = gsap.to(".dot", {
  scale: 1.2,
  duration: 0.8,
  repeat: -1,
  yoyo: true
});

pulse.timeScale(0.5); // play at half speed
```

A time scale of `2` plays twice as fast. It changes playback speed, not the destination values. You can set it later, for example in response to a control.

## 5. Infinite loops need an exit plan

Loops can draw attention, consume rendering work, and distract from reading. Prefer purposeful, subtle loops. If a component is removed or the user navigates away, pause or clean up the animation. Also consider whether a loop should stop after user interaction.

For changing values on every repeat, GSAP supports function-based values and `repeatRefresh`:

```js
gsap.to(".spark", {
  x: () => gsap.utils.random(-30, 30),
  duration: 0.4,
  repeat: 4,
  repeatRefresh: true
});
```

This is useful for variation. Keep random motion constrained so it does not move important content out of view.

## Exercises

1. With `repeat: 2`, how many times does a tween play in total?
2. What setting adds a pause between repeats?
3. Does `yoyo: true` by itself make a tween loop forever?
4. What does `pulse.timeScale(2)` do?
5. What is a risk of leaving many infinite loops running?

## Challenge

Create a small indicator that gently pulses twice, pauses briefly between pulses, and then stops. Make it return to its original scale after each pulse. Then make a second version that loops forever, and add a button that pauses that loop.

## Answers

1. Three plays: the first play and two repeats.
2. `repeatDelay`.
3. No. It alternates direction when repeats occur; set a repeat count, or use `repeat: -1` for an endless loop.
4. It plays twice as fast.
5. They can distract users and keep unnecessary animation work active.

**Challenge example:**

```js
gsap.to(".indicator", {
  scale: 1.12,
  duration: 0.45,
  repeat: 2,
  repeatDelay: 0.3,
  yoyo: true,
  ease: "sine.inOut"
});

const loop = gsap.to(".looping-indicator", {
  scale: 1.08,
  duration: 0.8,
  repeat: -1,
  yoyo: true,
  ease: "sine.inOut"
});
document.querySelector(".pause")?.addEventListener("click", () => loop.pause());
```

## Further reading

- [GSAP Tween configuration](https://gsap.com/docs/v3/GSAP/Tween/)
- [GSAP animation control methods](https://gsap.com/docs/v3/GSAP/Animation/)
