# Chapter 038: Create Reusable Animation Patterns and Test Them

## Learning goals

You will package a repeated animation as a function, scope it to component targets, test final states deterministically, and verify cleanup and accessibility conditions.

## 1. Make a small animation factory

A factory function can return a timeline for one component:

```js
function createCardIntro(card) {
  const title = card.querySelector(".title");
  const image = card.querySelector(".image");

  return gsap.timeline({ paused: true })
    .from(title, { y: 12, opacity: 0, duration: 0.3 })
    .from(image, { scale: 0.94, opacity: 0, duration: 0.4 }, "<");
}

const cards = gsap.utils.toArray(".card");
const intros = cards.map(createCardIntro);
intros.forEach((intro) => intro.play());
```

Pass each component element into the function instead of using a global selector inside it. That makes the function safer when a page renders several cards.

## 2. Keep component behavior together

A useful reusable helper has a clear input and returns something the caller can control or clean up. Do not turn every single tween into a helper. Extract a pattern when it appears repeatedly or when naming it makes the behavior easier to understand.

For framework components, put setup and cleanup in the framework's lifecycle. In React, use the `useGSAP()` hook. In vanilla JavaScript, scope related animations with `gsap.context()` and return a cleanup function.

## 3. Test a final state without waiting

A paused timeline can be moved to its end in a deterministic check:

```js
const intro = gsap.timeline({ paused: true });
intro.to(".box", { x: 100, duration: 1 });

intro.progress(1);
console.assert(Math.round(gsap.getProperty(".box", "x")) === 100);
```

This is useful for checking a final value without waiting a real second. Keep tests focused: verify the target, destination, cleanup, and user-visible behavior rather than internal timing implementation details.

## 4. Test interaction and cleanup

Manually or with browser automation, verify:

- A button starts the expected animation once.
- Repeated clicks do not create uncontrolled competing tweens.
- Removing a component stops its animations and triggers.
- Reduced-motion users get a stable, understandable state.
- Keyboard focus and semantic state remain correct.
- Scroll animations behave in both directions and at responsive sizes.

Animation tests can become flaky if they depend on real time. Prefer controlled playhead state or assert stable end conditions.

## Exercises

1. Why should a reusable card animation receive its card element as an argument?
2. What can `timeline.progress(1)` help you test?
3. Why should tests avoid waiting on exact real-time frame boundaries?
4. Name two cleanup or accessibility checks for an animation component.

## Challenge

Create a reusable card intro function, instantiate it for two separate cards, and write a test that advances one timeline to its end and checks the final transform. Also verify the other card is not accidentally selected by the first component's animation.

## Answers

1. It keeps the animation scoped to that card rather than affecting matching elements elsewhere.
2. It places the playhead at the end so the final state can be checked immediately.
3. Browser timing and frame scheduling vary, which can make exact-time assertions flaky.
4. Examples: revert on unmount, remove listeners, honor reduced motion, preserve keyboard access, or keep labels/state in sync.

**Challenge example:**

```js
function createNudge(card) {
  return gsap.timeline({ paused: true })
    .to(card.querySelector(".icon"), { rotation: 12, duration: 0.2 })
    .to(card.querySelector(".icon"), { rotation: 0, duration: 0.2 });
}

const first = createNudge(document.querySelector(".card-one"));
first.progress(1);
console.assert(Math.round(gsap.getProperty(".card-one .icon", "rotation")) === 0);
```

## Further reading

- [GSAP Timeline](https://gsap.com/docs/v3/GSAP/Timeline/)
- [GSAP context cleanup](https://gsap.com/docs/v3/GSAP/gsap.context/)
- [GSAP and React](https://gsap.com/resources/React/)
