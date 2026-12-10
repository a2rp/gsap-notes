# Chapter 040: Production Checklist and Maintenance

## Learning goals

You will review an animation project before release, verify accessibility and lifecycle cleanup, check current GSAP documentation, and plan safe maintenance.

## 1. Confirm the interaction has a purpose

For each animation, ask:

- What information or feedback does this motion provide?
- Can a user still understand the page if the animation does not run?
- Does it respect reduced-motion preferences?
- Can a user control or interrupt movement when needed?

Remove decorative effects that delay the task or compete with reading.

## 2. Review implementation quality

- Import only the plugins used and register them before use.
- Use timelines for related sequences and scoped targets for components.
- Revert contexts and kill plugin instances when components are removed.
- Remove `markers: true`, debug logs, and temporary test code.
- Avoid competing tweens on the same property.
- Check that delayed callbacks and event listeners are cleaned up.

## 3. Check responsiveness and accessibility

- Test narrow and wide viewport sizes, orientation changes, and browser zoom.
- Test keyboard navigation, visible focus, and semantic links and buttons.
- Confirm content remains visible and understandable with JavaScript disabled or motion reduced.
- Check scroll-based scenes on touch devices and with keyboard scrolling.
- Inspect SplitText output with assistive technology when used.

## 4. Check performance and rendering

- Profile the production build on a lower-powered device.
- Reduce unnecessary active loops and large batches of targets.
- Prefer transforms and opacity for common visual motion when they fit the design, but measure the actual page.
- Wait for significant layout changes before refreshing ScrollTrigger.
- Confirm there are no console errors or duplicate triggers after navigating between components.

## 5. Maintain dependencies and documentation

GSAP, bundlers, and browser behavior can change. Before release, check the current official installation guide, plugin pages, and migration notes. Update dependencies intentionally, run the project build, and retest the animations most affected by the change. Avoid pasting package versions or API examples from old tutorials without checking them.

A useful maintenance note records the purpose of each plugin, the responsive and reduced-motion behavior, and any important scroll positions or layout assumptions.

## 6. Final release checklist

- [ ] Production build succeeds.
- [ ] All relevant pages load without console errors.
- [ ] Plugin imports and registration are correct.
- [ ] Every animation target exists when setup runs.
- [ ] ScrollTrigger start/end positions work in both scroll directions.
- [ ] Responsive and reduced-motion states have been tested.
- [ ] Keyboard users can operate the controls.
- [ ] Cleanup removes GSAP effects, plugin instances, and custom listeners.
- [ ] Debug markers and temporary code are removed.
- [ ] Documentation and dependency versions have been checked against current official sources.

## Exercises

1. Name three things to check before publishing a ScrollTrigger scene.
2. Why should plugin versions and installation steps be checked before release?
3. What must be removed when a component with custom event listeners unmounts?
4. Name one test that goes beyond checking the animation visually on your own machine.

## Challenge

Run the capstone project through the checklist above. Record one issue you find, fix it, then rebuild and retest. Add a short maintenance note describing plugin usage, reduced-motion behavior, and how the animation lifecycle is cleaned up.

## Answers

1. Start/end positions, both scroll directions, layout refresh behavior, and mobile/touch usability are examples.
2. APIs, package guidance, and supported behavior can evolve.
3. Remove its event listeners and revert or kill its GSAP animations and plugin instances.
4. Examples: keyboard-only testing, reduced-motion testing, mobile viewport testing, or profiling on a lower-powered device.

## Further reading

- [GSAP documentation](https://gsap.com/docs/v3/)
- [GSAP installation](https://gsap.com/docs/v3/Installation/)
- [GSAP accessibility](https://gsap.com/resources/a11y/)
- [GSAP migration guide](https://gsap.com/resources/)
