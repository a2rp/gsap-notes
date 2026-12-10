# Chapter 029: Use GSAP in React with `useGSAP()`

## Learning goals

You will install the GSAP React hook, scope animations to a component, let the hook clean up on unmount, and safely animate in response to a user interaction.

## 1. Install and register the hook

Install GSAP and the React integration in the React project:

```bash
npm install gsap @gsap/react
```

Import the hook and register it with GSAP:

```jsx
import { useRef } from "react";
import { gsap } from "gsap";
import { useGSAP } from "@gsap/react";

gsap.registerPlugin(useGSAP);
```

`useGSAP()` wraps GSAP context cleanup for React. Animations created while the hook callback runs are reverted when the component unmounts.

## 2. Scope selectors to the component

Use a ref as a container scope so a selector such as `.box` only matches descendants of this component:

```jsx
export function AnimatedCard() {
  const container = useRef(null);

  useGSAP(() => {
    gsap.from(".box", {
      y: 18,
      opacity: 0,
      duration: 0.5,
      ease: "power2.out"
    });
  }, { scope: container });

  return (
    <section ref={container}>
      <div className="box">Welcome</div>
    </section>
  );
}
```

The scope helps when a page renders multiple cards with the same class. Each hook instance animates its own descendants rather than every `.box` on the page.

## 3. Animate after user interaction safely

An animation created inside `useGSAP()` is recorded automatically. A click handler runs later, so wrap it with `contextSafe()`:

```jsx
export function InteractiveCard() {
  const container = useRef(null);

  const { contextSafe } = useGSAP(() => {
    gsap.from(".box", { opacity: 0, y: 12, duration: 0.4 });
  }, { scope: container });

  const handleClick = contextSafe(() => {
    gsap.to(".box", { rotation: "+=8", duration: 0.25 });
  });

  return (
    <section ref={container}>
      <div className="box">Click the button</div>
      <button onClick={handleClick}>Nudge</button>
    </section>
  );
}
```

`contextSafe()` makes the later-created tween part of the hook's cleanup context and applies the selector scope. React's `onClick` handler is managed by React; if you manually attach a DOM listener, remove it in cleanup as well.

## 4. Dependencies and updates

By default, `useGSAP()` runs once for the component lifecycle. If an animation depends on changing props or state, provide dependencies. Use `revertOnUpdate: true` when the previous GSAP setup should be reverted and rebuilt on every dependency change:

```jsx
useGSAP(() => {
  gsap.to(".box", { x: distance, duration: 0.5 });
}, {
  scope: container,
  dependencies: [distance],
  revertOnUpdate: true
});
```

Do not create a new animation on every render. Let React render the content and use the hook for the imperative animation lifecycle.

## 5. Strict Mode and server rendering

React development Strict Mode may run effect setup and cleanup more than once to reveal lifecycle bugs. Proper cleanup prevents duplicate animations. For server-rendered React frameworks, run GSAP only in client components where `window` and DOM elements exist; Next.js App Router components using the hook need a client boundary such as `"use client"`.

## Exercises

1. Which package provides `useGSAP()`?
2. What does the `scope` option do?
3. Why should an event-driven animation use `contextSafe()`?
4. When should you set `revertOnUpdate: true`?
5. Where should GSAP animation code run in a server-rendered app?

## Challenge

Create a React card with an entrance animation and a button that rotates its icon when clicked. Render two card instances and verify that each entrance animation stays inside its own component. Confirm animations are cleaned up when a card unmounts.

## Answers

1. `@gsap/react`.
2. It limits selector text in the hook to descendants of the referenced element.
3. The click runs after the hook callback, so wrapping it ensures its animations are recorded for cleanup and selectors remain scoped.
4. When the old GSAP animations should be reverted and recreated whenever a dependency changes.
5. In client-side code where DOM elements are available.

## Further reading

- [GSAP and React guide](https://gsap.com/resources/React/)
- [GSAP `context()`](https://gsap.com/docs/v3/GSAP/gsap.context/)
