# Chapter 023: Configure ScrollTrigger Start, End, and Toggle Actions

## Learning goals

You will position start and end points, read common trigger expressions, control playback when the trigger enters or leaves, and use markers for debugging.

## 1. Understand start and end expressions

ScrollTrigger positions compare a point on the trigger element with a point in the viewport. For example:

```js
scrollTrigger: {
  trigger: ".section",
  start: "top center",
  end: "bottom top"
}
```

`"top center"` means the top of the trigger reaches the viewport center. `"bottom top"` means the bottom of the trigger reaches the top of the viewport. The first keyword refers to the trigger; the second refers to the viewport or scroller.

You can use values such as `"top 80%"`, where 80% is measured down the viewport. Exact start and end depend on page layout, viewport size, and scroll position. Use markers to see the positions while debugging.

## 2. Choose what happens on enter and leave

`toggleActions` lists four actions in this order: `onEnter`, `onLeave`, `onEnterBack`, and `onLeaveBack`.

```js
gsap.from(".panel", {
  y: 30,
  opacity: 0,
  duration: 0.6,
  scrollTrigger: {
    trigger: ".panel",
    start: "top 80%",
    end: "bottom 20%",
    toggleActions: "play none none reverse"
  }
});
```

The example plays when the trigger enters and reverses when the trigger leaves back across its start point. Common actions include `play`, `pause`, `resume`, `reverse`, `restart`, `reset`, `complete`, and `none`.

If the tween begins from hidden values, `reset` may make the element invisible again when it returns to the start. Test every scroll direction and choose an action pattern that does not leave content in a confusing state.

## 3. Toggle a class instead of animating

ScrollTrigger can add or remove a class while the trigger is active:

```js
ScrollTrigger.create({
  trigger: ".section",
  start: "top center",
  end: "bottom center",
  toggleClass: { targets: ".site-header", className: "is-active" }
});
```

Use a class when CSS should represent an active state. Keep the active state understandable without relying only on a color or motion effect.

## 4. Use markers only while debugging

```js
scrollTrigger: {
  trigger: ".section",
  start: "top 80%",
  end: "bottom 20%",
  markers: true
}
```

Markers show trigger boundaries and labels in the page. Remove them before committing or publishing. If start and end markers are too close, the trigger region may be too short for the intended interaction.

## Exercises

1. In `"top 80%"`, what does the first `top` refer to?
2. Name the four positions described by `toggleActions` in their order.
3. Which action reverses a tween?
4. Why should debugging markers be removed before publishing?

## Challenge

Create a section reveal that plays on enter and reverses when the section leaves back across its start. Add markers, scroll in both directions, and adjust the start point until it triggers at a comfortable moment. Remove markers when finished.

## Answers

1. The top edge of the trigger element.
2. `onEnter`, `onLeave`, `onEnterBack`, `onLeaveBack`.
3. `reverse`.
4. They are visual debugging guides, not part of the intended page design.

**Challenge example:**

```js
gsap.from(".story", {
  x: -24,
  opacity: 0,
  duration: 0.55,
  scrollTrigger: {
    trigger: ".story",
    start: "top 82%",
    toggleActions: "play none none reverse",
    markers: true // remove before publishing
  }
});
```

## Further reading

- [ScrollTrigger start and end](https://gsap.com/docs/v3/Plugins/ScrollTrigger/)
- [ScrollTrigger toggle actions](https://gsap.com/docs/v3/Plugins/ScrollTrigger/)
