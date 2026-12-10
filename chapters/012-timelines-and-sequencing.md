# Chapter 012: Timelines and Sequencing

## Learning goals

You will place several tweens on one timeline, sequence them without stacking arbitrary delays, and use timeline defaults to keep related animations consistent.

## 1. Why use a timeline?

A timeline is a container for tweens and other timelines. Its playhead coordinates the children. By default, each tween you append starts when the previous one ends, so the order of code reads like the order of the animation.

```js
const intro = gsap.timeline();

intro
  .from(".title", { y: 24, opacity: 0, duration: 0.6 })
  .from(".description", { y: 16, opacity: 0, duration: 0.5 })
  .from(".button", { scale: 0.9, opacity: 0, duration: 0.35 });
```

This is easier to adjust than three unrelated tweens with carefully calculated delays. You can also control the entire sequence as one animation. Later chapters cover labels, overlap positions, and playback controls.

## 2. Create and append tweens

Create a timeline with `gsap.timeline()`. Then use its `.to()`, `.from()`, and `.fromTo()` methods to append child tweens:

```js
const scene = gsap.timeline();

scene
  .to(".sun", { y: -40, duration: 0.8 })
  .to(".cloud", { x: 100, duration: 1 })
  .to(".sun", { opacity: 0.5, duration: 0.4 });
```

These methods add the tween to `scene`. By contrast, `gsap.to(".sun", ...)` creates a standalone tween on the global timeline; it is not automatically a child of `scene`.

## 3. Set shared defaults

If the child tweens share a duration or ease, set defaults on the timeline:

```js
const intro = gsap.timeline({
  defaults: {
    duration: 0.5,
    ease: "power2.out"
  }
});

intro
  .from("h1", { y: 20, opacity: 0 })
  .from("p", { y: 12, opacity: 0 })
  .from("button", { scale: 0.96, opacity: 0 });
```

A child can still set its own value. For example, add `duration: 1` to one child when it should run longer. Defaults reduce repetition, but do not hide important differences between children.

## 4. Use a timeline for a small story

A timeline can make an interaction understandable: first reveal the label, then show the control, then bring in supporting detail. The sequence should not block the user from reading or using the page. Use a timeline because the steps have a relationship, not merely because there are several tweens.

```js
const modalIntro = gsap.timeline();
modalIntro
  .from(".modal", { y: 18, opacity: 0, duration: 0.35 })
  .from(".modal__content", { opacity: 0, duration: 0.25 });
```

## Common mistakes

- Calling `gsap.to()` instead of `timeline.to()` and expecting the tween to be part of the sequence.
- Adding many `delay` values instead of using a timeline.
- Giving every tween unrelated durations that make the sequence feel inconsistent.
- Animating content in a way that delays access to an important action.

## Exercises

1. What does a timeline group together?
2. In a timeline, what is the default start time of a tween appended after another one?
3. Does `gsap.to()` automatically add its tween to a variable named `intro`?
4. How do you provide a shared duration to a timeline's children?

## Challenge

Create a three-step welcome sequence: a title enters, a paragraph appears, then a button becomes visible. Use a timeline with shared defaults, and make one step longer by overriding the default duration. Ensure the final page remains usable if motion is not shown.

## Answers

1. Tweens and nested timelines that should be coordinated on one playhead.
2. The end of the previous tween, unless you specify another position.
3. No. Use `intro.to(...)` or add the standalone tween explicitly.
4. Pass a `defaults` object when creating the timeline.

**Challenge example:**

```js
const welcome = gsap.timeline({ defaults: { ease: "power2.out", duration: 0.45 } });
welcome
  .from("h1", { y: 20, opacity: 0 })
  .from("p", { y: 12, opacity: 0, duration: 0.7 })
  .from("button", { scale: 0.95, opacity: 0 });
```

## Further reading

- [GSAP Timeline](https://gsap.com/docs/v3/GSAP/Timeline/)
- [Timeline methods](https://gsap.com/docs/v3/GSAP/Timeline/to())
