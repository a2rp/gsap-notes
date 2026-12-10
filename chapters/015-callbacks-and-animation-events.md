# Chapter 015: Callbacks and Animation Events

## Learning goals

You will run a function when a tween starts, updates, completes, repeats, or finishes in reverse, and keep callback work lightweight.

## 1. A callback is a function GSAP calls for you

Callbacks let application code respond to the animation's lifecycle. Put them in the tween configuration:

```js
gsap.to(".toast", {
  y: 0,
  duration: 0.5,
  onStart: () => console.log("Toast started"),
  onComplete: () => console.log("Toast finished")
});
```

`onStart` runs when the tween begins. `onComplete` runs when it reaches the end. The callback is a function value; use `() => { ... }` or a named function, not a string of code.

## 2. Useful lifecycle callbacks

- `onStart`: the animation begins.
- `onUpdate`: the playhead changes and the tween updates.
- `onComplete`: the animation finishes at its end.
- `onRepeat`: a repeated animation starts another cycle.
- `onReverseComplete`: a reversed animation reaches its beginning.
- `onInterrupt`: the animation is interrupted before normal completion.

Not every interaction needs callbacks. Add one when the rest of your interface must respond, such as updating a status message after a transition.

## 3. Use callbacks with a timeline

Timelines accept callbacks too:

```js
const intro = gsap.timeline({
  onComplete: () => {
    document.querySelector(".status").textContent = "Ready";
  }
});

intro
  .from(".panel", { opacity: 0, y: 12, duration: 0.4 })
  .from(".button", { opacity: 0, duration: 0.3 });
```

The timeline callback runs when the whole sequence completes, rather than when an individual child finishes. This is useful when an application state depends on the complete sequence.

## 4. Keep `onUpdate` light

`onUpdate` can run many times per second. Avoid expensive work, repeated layout reads, network requests, or large DOM updates there. If you need to display a number that follows an animated object, update only the small output and avoid rebuilding a large page every frame.

```js
const model = { progress: 0 };
const output = document.querySelector(".progress-value");

gsap.to(model, {
  progress: 100,
  duration: 1,
  onUpdate: () => {
    if (output) output.textContent = Math.round(model.progress).toString();
  }
});
```

Later chapters cover animating plain JavaScript objects in more detail.

## 5. Avoid triggering the same side effect twice

A callback can run again if an animation repeats or is played again. Make side effects safe to repeat, or guard them with application state. Do not assume `onComplete` means a user has submitted data; it only means the tween finished.

## Exercises

1. Which callback runs when the whole timeline reaches its end?
2. Which callback can run many times during a tween?
3. Why should a network request not be started inside `onUpdate`?
4. What does `onReverseComplete` indicate?

## Challenge

Animate a small progress value from 0 to 100. Update a nearby text label during the tween, then set an accessible status message in `onComplete`. Ensure the update does not recreate the entire page on every frame.

## Answers

1. The timeline's `onComplete` callback.
2. `onUpdate`.
3. It may run repeatedly and create many requests while the animation is moving.
4. The animation has reached its starting point while playing backward.

**Challenge example:**

```js
const progress = { value: 0 };
const label = document.querySelector(".progress-label");
const status = document.querySelector(".status");

gsap.to(progress, {
  value: 100,
  duration: 1.2,
  onUpdate: () => {
    if (label) label.textContent = `${Math.round(progress.value)}%`;
  },
  onComplete: () => {
    if (status) status.textContent = "Progress complete";
  }
});
```

## Further reading

- [GSAP callbacks](https://gsap.com/docs/v3/GSAP/gsap.to/)
- [Animation callbacks and events](https://gsap.com/docs/v3/GSAP/Animation/)
