# Chapter 034: Use ScrollToPlugin for Page Navigation

## Learning goals

You will animate the page to a target, offset a sticky header, let the user interrupt the movement, and preserve a native navigation path.

## 1. Load ScrollToPlugin

ScrollToPlugin lets a GSAP tween control scrolling. Import and register it in a module project:

```js
import { gsap } from "gsap";
import { ScrollToPlugin } from "gsap/ScrollToPlugin";

gsap.registerPlugin(ScrollToPlugin);
```

## 2. Scroll to a page section

```js
gsap.to(window, {
  duration: 0.8,
  ease: "power2.inOut",
  scrollTo: {
    y: "#contact",
    offsetY: 72,
    autoKill: true
  }
});
```

The `y` target can be a selector or a numeric scroll position. `offsetY` leaves room for a sticky header. `autoKill: true` allows the tween to stop if the user manually scrolls during the animation.

## 3. Keep a native link available

For ordinary section navigation, use a real anchor such as `<a href="#contact">Contact</a>`. Native links work without JavaScript and give users familiar browser behavior. Add a custom animated scroll only when it improves the experience, and preserve the destination hash and focus behavior where appropriate.

Do not replace every link with a generic button. The HTML should still express the navigation destination. When intercepting an anchor, test keyboard use, browser back/forward behavior, reduced motion, and JavaScript-disabled fallback.

## 4. Scroll inside a container

ScrollToPlugin can also target a scrollable element rather than the whole window. The target container must have scrolling enabled and a meaningful height. Use the container's scroll area and plugin documentation to configure the correct target for the project's layout.

## Exercises

1. What does `offsetY` help with?
2. Why is `autoKill: true` useful?
3. Why should a section navigation still have a real `href`?
4. What should you test when customizing anchor scrolling?

## Challenge

Create a table-of-contents link to a section below a sticky header. Keep a native anchor as the fallback, optionally animate the window with ScrollToPlugin, and make sure keyboard focus and the URL hash still identify the destination.

## Answers

1. It leaves an offset, for example to keep a sticky header from covering the section heading.
2. It lets the user interrupt the tween by scrolling manually.
3. Native navigation works without JavaScript and communicates the link's actual destination.
4. Keyboard behavior, focus, history/hash behavior, reduced motion, and fallback navigation.

**Animation example:**

```js
gsap.to(window, {
  duration: 0.7,
  scrollTo: { y: "#contact", offsetY: 72, autoKill: true },
  ease: "power2.inOut"
});
```

## Further reading

- [ScrollToPlugin documentation](https://gsap.com/docs/v3/Plugins/ScrollToPlugin/)
- [MDN: URL fragments](https://developer.mozilla.org/en-US/docs/Web/URI/Reference/Fragment)
