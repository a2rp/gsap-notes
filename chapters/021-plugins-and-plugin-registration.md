# Chapter 021: GSAP Plugins and Plugin Registration

## Learning goals

You will understand what a GSAP plugin adds, register a plugin before using it, distinguish core features from separately imported plugins, and choose plugins intentionally.

## 1. What is a plugin?

GSAP's core includes tweens, timelines, eases, and common property support. A plugin adds specialized behavior while keeping the basic core focused. Examples include ScrollTrigger for scroll-based control, Flip for layout-state transitions, MotionPathPlugin for motion along a path, and Draggable for pointer-driven dragging.

A plugin is JavaScript code that must be loaded before use. In a module project, import it and register it:

```js
import { gsap } from "gsap";
import { ScrollTrigger } from "gsap/ScrollTrigger";

gsap.registerPlugin(ScrollTrigger);
```

Then use its features in a tween or create a plugin instance. Each plugin has its own documentation and setup requirements.

## 2. Why register?

Registration connects the plugin to the GSAP core. It also helps module bundlers preserve the plugin when removing unused code. Register plugins near the imports in your application entry point, before any animation uses them.

```js
import { gsap } from "gsap";
import { Flip } from "gsap/Flip";

gsap.registerPlugin(Flip);
```

It is safe to register a plugin more than once, but a centralized registration file makes dependencies easier to see.

## 3. Core features versus plugins

Not every feature needs a separate import. GSAP's core and core plugins handle common CSS and attribute animation. Specialized features such as ScrollTrigger need an explicit plugin import in a module project. Check the current official installation guide because package contents and integration guidance can change.

## 4. Organize plugin setup

A project can keep plugin imports in one module:

```js
// animations/gsap-setup.js
import { gsap } from "gsap";
import { ScrollTrigger } from "gsap/ScrollTrigger";
import { Flip } from "gsap/Flip";

gsap.registerPlugin(ScrollTrigger, Flip);

export { gsap, ScrollTrigger, Flip };
```

Other files can import from this setup module. Use this pattern only when it makes the project clearer; a tiny demo may be easier with imports in one file.

## 5. Plugin choice and bundle size

Do not load a plugin just because it exists. First define the effect you need, then check whether core GSAP already provides it. Add only the necessary plugin and register it. This makes project dependencies easier to maintain and reduces unnecessary code.

## Exercises

1. What does a GSAP plugin add?
2. What two steps should happen before a module-based project uses ScrollTrigger?
3. Does every GSAP feature require a separate plugin import?
4. Why can centralizing plugin registration help a growing project?

## Challenge

Set up a module that imports GSAP and one plugin. Register it, then create a small demo that uses that plugin. Add a comment explaining why the plugin is required and list one core feature that does not require a separate plugin import.

## Answers

1. Specialized functionality beyond the core animation features.
2. Import `ScrollTrigger` and call `gsap.registerPlugin(ScrollTrigger)` before using it.
3. No. Common tweens and timelines are part of the core; some specialized features need separate plugins.
4. It makes the application's plugin dependencies visible and prevents forgotten registration in another module.

**Challenge setup example:**

```js
import { gsap } from "gsap";
import { ScrollTrigger } from "gsap/ScrollTrigger";

gsap.registerPlugin(ScrollTrigger);
// Core example without another plugin import:
gsap.to(".box", { x: 100, duration: 0.6 });
```

## Further reading

- [GSAP plugins](https://gsap.com/docs/v3/Plugins/)
- [GSAP installation](https://gsap.com/docs/v3/Installation/)
- [ScrollTrigger](https://gsap.com/docs/v3/Plugins/ScrollTrigger/)
