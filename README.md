# GSAP Notes

A complete beginner-friendly course for learning GSAP through practical examples. It starts with animation and tween fundamentals, then builds through timelines, SVG, ScrollTrigger, plugins, React, accessibility, performance, and a complete landing-page capstone.

Every chapter includes explanations, code examples, exercises, a challenge, and answers so you can practice before checking your work.

## Who this course is for

This course is for learners who know basic HTML, CSS, and JavaScript and want to create purposeful web animations. You do not need prior experience with GSAP. Chapters 001–020 focus on the core API; later chapters introduce plugins and real-world integration.

## What you will learn

- Install GSAP in a plain JavaScript or Vite project.
- Create tweens, choose eases, stagger targets, and choreograph timelines.
- Animate CSS properties, SVG, and JavaScript data.
- Control animations with callbacks, playhead methods, and timeline labels.
- Build scroll-driven motion with ScrollTrigger and use other plugins for specialized tasks.
- Integrate GSAP with React and clean up animations safely.
- Respect reduced-motion preferences, improve performance, debug issues, and prepare a project for release.

## Getting started

Create a practice project and install GSAP:

~~~bash
npm create vite@latest gsap-practice -- --template vanilla
cd gsap-practice
npm install
npm install gsap
npm run dev
~~~

In a Vite JavaScript entry file, import the library and create a tween:

~~~js
import { gsap } from "gsap";

gsap.to(".box", { x: 120, duration: 0.6, ease: "power2.out" });
~~~

For plugins, follow their individual chapters and current official installation instructions. Many plugins need to be imported and registered before use.

## How to study

1. Read the chapters in order. Each topic builds on the ideas before it.
2. Run each example in your own practice project and change its values.
3. Try the exercises and challenge before reading the answers in that chapter.
4. Test scroll, touch, keyboard, responsive, and reduced-motion behavior for interactive examples.
5. Check the official GSAP documentation for current installation and API details; library behavior can change over time.

## Course contents

- [Animation and GSAP fundamentals](chapters/001-animation-and-gsap-fundamentals.md)
- [Install GSAP and load plugins](chapters/002-install-gsap-and-load-plugins.md)
- [Set up a plain HTML or Vite project](chapters/003-set-up-a-plain-html-or-vite-project.md)
- [Animation targets and selectors](chapters/004-animation-targets-and-selectors.md)
- [Tweens, properties, and configuration](chapters/005-tweens-properties-and-configuration.md)
- [Create animations with gsap.to](chapters/006-gsap-to-animations.md)
- [Use gsap.from, fromTo, and set](chapters/007-gsap-from-fromto-and-set.md)
- [Animate CSS properties and transforms](chapters/008-css-properties-and-transforms.md)
- [Easing and motion feel](chapters/009-easing-and-motion-feel.md)
- [Delay, repeat, yoyo, and time scale](chapters/010-delay-repeat-yoyo-and-time-scale.md)
- [Create staggered animations](chapters/011-staggered-animations.md)
- [Timelines and sequencing](chapters/012-timelines-and-sequencing.md)
- [Control timing with the position parameter](chapters/013-timeline-position-parameter.md)
- [Use timeline labels and nested timelines](chapters/014-timeline-labels-and-nesting.md)
- [Callbacks and animation events](chapters/015-callbacks-and-animation-events.md)
- [Control animations: play, pause, reverse, and progress](chapters/016-control-play-pause-reverse-and-progress.md)
- [Animate SVG elements and attributes](chapters/017-animate-svg-and-attributes.md)
- [Animate JavaScript objects and arrays](chapters/018-animate-javascript-objects-and-arrays.md)
- [Use keyframes for complex motion](chapters/019-keyframes-and-complex-motion.md)
- [GSAP utility methods](chapters/020-gsap-utility-methods.md)
- [GSAP plugins and plugin registration](chapters/021-plugins-and-plugin-registration.md)
- [Build your first ScrollTrigger animation](chapters/022-scrolltrigger-first-scroll-animation.md)
- [Configure ScrollTrigger start, end, and toggle actions](chapters/023-scrolltrigger-start-end-and-toggle-actions.md)
- [Use scrub and scroll progress](chapters/024-scrolltrigger-scrub-and-scroll-progress.md)
- [Pin and snap sections with ScrollTrigger](chapters/025-scrolltrigger-pinning-and-snapping.md)
- [Combine ScrollTrigger with timelines and refresh](chapters/026-scrolltrigger-with-timelines-and-refresh.md)
- [Build responsive animations with matchMedia](chapters/027-responsive-animation-with-matchmedia.md)
- [Manage animation context, cleanup, and revert](chapters/028-context-cleanup-and-revert.md)
- [Use GSAP in React with useGSAP](chapters/029-gsap-in-react-and-usegsap.md)
- [Build interactions with Draggable and Observer](chapters/030-draggable-and-observer-plugins.md)
- [Animate along a path with MotionPathPlugin](chapters/031-motionpath-plugin.md)
- [Create layout transitions with Flip](chapters/032-flip-plugin-for-layout-transitions.md)
- [Animate text with SplitText and text plugins](chapters/033-splittext-and-text-plugins.md)
- [Use ScrollToPlugin for page navigation](chapters/034-scrolltoplugin-and-navigation.md)
- [Accessibility and reduced-motion support](chapters/035-accessibility-and-reduced-motion.md)
- [Improve animation performance and rendering](chapters/036-performance-and-rendering.md)
- [Debug common GSAP problems](chapters/037-debugging-common-gsap-problems.md)
- [Create reusable animation patterns and test them](chapters/038-reusable-animation-patterns-and-testing.md)
- [Capstone: build an interactive landing page](chapters/039-capstone-build-an-interactive-landing-page.md)
- [Production checklist and maintenance](chapters/040-production-checklist-and-maintenance.md)

## Official documentation

- [GSAP documentation](https://gsap.com/docs/v3/)
- [GSAP installation](https://gsap.com/docs/v3/Installation/)
- [GSAP plugins](https://gsap.com/docs/v3/Plugins/)
- [GSAP and React](https://gsap.com/resources/React/)
- [GSAP accessibility guide](https://gsap.com/resources/a11y/)
- [Vite guide](https://vite.dev/guide/)

## License

These learning notes are provided under the MIT License. See [LICENSE](LICENSE).
