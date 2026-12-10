# Chapter 005: Tweens, Properties, and Configuration

## Learning goals

You will read a tween configuration object, distinguish animated properties from special tween settings, choose useful duration and easing values, and animate more than one property together.

## 1. The shape of a tween

A tween needs a target and a configuration object. The target identifies what changes; the object contains destination values and settings for the animation.

```js
gsap.to(".card", {
  x: 80,
  opacity: 1,
  duration: 0.6,
  ease: "power2.out"
});
```

Here, `x` and `opacity` describe animated properties. `duration` and `ease` are special tween settings that control timing and motion. The object is ordinary JavaScript syntax: property names are followed by colons, and entries are separated by commas.

## 2. Property values

For CSS targets, GSAP can animate many CSS properties. Common examples are `x`, `y`, `rotation`, `scale`, `opacity`, `width`, `height`, `color`, and `backgroundColor`. GSAP transform shortcuts such as `x`, `y`, `scale`, and `rotation` make common transforms easier to write.

```js
gsap.to(".card", {
  x: 40,
  rotation: 3,
  scale: 1.04,
  opacity: 0.9,
  duration: 0.4
});
```

Use values that make sense for the property. `opacity` normally ranges from `0` (transparent) to `1` (opaque). A `rotation` value is in degrees. `x: 40` is a translation of 40 CSS pixels. Some properties need units or have constraints; check the property's expected CSS format if a value does not behave as expected.

## 3. Timing and easing

`duration` is the tween length in seconds. `ease` changes how quickly the value moves during that duration. For example, `"none"` is linear, while `"power2.out"` starts quickly and slows near the end.

```js
gsap.to(".notice", {
  y: 0,
  duration: 0.7,
  ease: "power2.out"
});
```

The animation still lasts 0.7 seconds when you change the ease; the feel changes, not the total duration. Avoid choosing an ease just because it looks dramatic. Match the ease to the task: a small interface hint often needs a calm finish.

## 4. Multiple properties in one tween

A tween can animate several properties for the same target at once. They share the tween's timing settings:

```js
gsap.to(".notification", {
  x: 0,
  opacity: 1,
  scale: 1,
  duration: 0.45,
  ease: "back.out(1.4)"
});
```

If different properties need different timing, use separate tweens or a timeline. Do not create several tweens that fight over the same property on the same element at the same time unless you deliberately control that interaction.

## 5. A settings object is not the same as CSS

This code is not valid CSS, but it is valid JavaScript configuration:

```js
{
  x: 100,       // animated property
  duration: 1,  // GSAP setting
  ease: "none" // GSAP setting
}
```

Do not put `duration` or `ease` inside a CSS rule expecting the browser to animate them. They are GSAP instructions, not CSS properties. Likewise, `x` is GSAP's transform shortcut, not a standard CSS property named `x`.

## 6. Add behavior after the tween completes

Callbacks are functions stored in the configuration object. They let your application respond to the animation lifecycle:

```js
gsap.to(".toast", {
  y: 0,
  duration: 0.4,
  onComplete: () => {
    console.log("The toast finished moving.");
  }
});
```

Callbacks should trigger application behavior, not contain another animation system. Later, a dedicated chapter explores start, update, repeat, and completion callbacks.

## Exercises

1. In this object, identify the animated properties and the special settings: `{ x: 60, duration: 1, opacity: 0.5, ease: "none" }`.
2. How long does a tween with `duration: 1.5` take?
3. Change this tween so it also rotates the target by 10 degrees: `gsap.to(".badge", { x: 50, duration: 0.5 })`.
4. Does changing `ease` change the value of `duration`? Explain.

## Challenge

Animate a button into view by changing its vertical position, opacity, and scale together. Choose a duration under one second and a gentle ease. Add an `onComplete` callback that writes a short message to the console.

## Answers

1. Animated properties: `x` and `opacity`. Special settings: `duration` and `ease`.
2. One and a half seconds.
3. Add `rotation: 10` to the tween object.
4. No. The duration remains the same; easing changes the rate of progress during that time.

**Challenge example:**

```js
gsap.from("button", {
  y: 16,
  opacity: 0,
  scale: 0.96,
  duration: 0.55,
  ease: "power2.out",
  onComplete: () => console.log("Button is ready")
});
```

## Further reading

- [GSAP `to()` method](https://gsap.com/docs/v3/GSAP/gsap.to/)
- [Tween configuration](https://gsap.com/docs/v3/GSAP/Tween/)
- [GSAP ease visualizer](https://gsap.com/docs/v3/Eases/)
