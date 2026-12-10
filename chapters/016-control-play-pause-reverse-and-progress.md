# Chapter 016: Control Animations with Play, Pause, Reverse, and Progress

## Learning goals

You will store an animation in a variable, pause and resume it, reverse or restart it, jump to a progress point, and decide when to kill it.

## 1. Keep a reference to the animation

Animation methods are available on the tween or timeline instance. Save the result returned by GSAP:

```js
const panelMotion = gsap.to(".panel", {
  x: 180,
  duration: 1,
  paused: true
});
```

`paused: true` prevents automatic playback. This is useful when a user control should start the animation. Without a saved reference, you have no convenient handle for controlling this specific tween.

## 2. Play, pause, resume, and restart

```js
panelMotion.play();
panelMotion.pause();
panelMotion.resume();
panelMotion.restart();
```

- `play()` moves forward from the current playhead.
- `pause()` stops the playhead and keeps the current visual state.
- `resume()` continues in the current direction.
- `restart()` returns to the beginning and plays again.

A button can call one of these methods:

```js
document.querySelector(".play")?.addEventListener("click", () => panelMotion.play());
document.querySelector(".pause")?.addEventListener("click", () => panelMotion.pause());
```

## 3. Reverse and inspect progress

```js
panelMotion.reverse();
panelMotion.progress(0.5);
```

`reverse()` plays toward the beginning. `progress()` ranges from `0` at the start to `1` at the end; passing a value sets the playhead there. Calling `progress()` with no value reads the current progress.

You can also use `seek()` to jump to a time or a timeline label:

```js
panelMotion.seek(0.4);
```

For user-controlled scrubbing, connect a range input to `progress()` and update it carefully so the input itself does not become a performance bottleneck.

## 4. Kill versus pause

`pause()` stops playback but retains the animation, so it can play later. `kill()` stops the animation and removes it from its target; use it when the animation will not be reused. Killing does not automatically restore the original styles. Later, context cleanup explains how to revert animation changes cleanly.

```js
panelMotion.kill();
```

## 5. Use a single animation for repeated interaction

For an open/close panel, keep a paused timeline and play or reverse it rather than creating a new tween on every click:

```js
const menu = gsap.timeline({ paused: true });
menu.to(".menu", { x: 0, duration: 0.3 });

function toggleMenu(isOpen) {
  if (isOpen) menu.play();
  else menu.reverse();
}
```

In a real interface, update the button's accessible state and ensure the menu remains usable even when animation is reduced or disabled.

## Exercises

1. Which method stops motion but keeps the animation available?
2. Which method plays toward the beginning?
3. What is the range for `progress()`?
4. Why might you store a timeline instead of creating a new one in every click handler?
5. Does `kill()` automatically restore the element's original CSS values?

## Challenge

Create a paused timeline for a panel. Add buttons for play, pause, reverse, and restart. Add a range input that displays the current progress when the user moves it. Prevent the range input from creating a new tween each time.

## Answers

1. `pause()`.
2. `reverse()`.
3. From `0` (start) to `1` (end).
4. Reusing one timeline avoids repeated competing animations and gives the controls one consistent playhead.
5. No. It stops and removes the animation; cleanup and restoration are separate concerns.

**Challenge example:**

```js
const panel = gsap.timeline({ paused: true });
panel.fromTo(".panel", { x: -240 }, { x: 0, duration: 0.4 });

document.querySelector("#play")?.addEventListener("click", () => panel.play());
document.querySelector("#pause")?.addEventListener("click", () => panel.pause());
document.querySelector("#reverse")?.addEventListener("click", () => panel.reverse());
document.querySelector("#restart")?.addEventListener("click", () => panel.restart());
document.querySelector("#scrub")?.addEventListener("input", (event) => {
  panel.progress(Number(event.target.value));
});
```

## Further reading

- [GSAP Animation control methods](https://gsap.com/docs/v3/GSAP/Animation/)
- [Timeline methods](https://gsap.com/docs/v3/GSAP/Timeline/)
