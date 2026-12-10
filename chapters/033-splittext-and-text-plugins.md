# Chapter 033: Animate Text with SplitText and TextPlugin

## Learning goals

You will animate words or lines with SplitText, replace text over time with TextPlugin, keep responsive line splits synchronized, and avoid making important content inaccessible.

## 1. Split text into animatable pieces

SplitText creates elements for text components such as words, characters, or lines. Import and register it:

```js
import { gsap } from "gsap";
import { SplitText } from "gsap/SplitText";

gsap.registerPlugin(SplitText);
```

Then animate the resulting word elements:

```js
const split = SplitText.create(".headline", { type: "words" });
gsap.from(split.words, {
  y: 18,
  autoAlpha: 0,
  duration: 0.45,
  stagger: 0.06
});
```

Only split what you need. Splitting a long page into thousands of characters creates unnecessary elements and animation work.

## 2. Keep line splitting responsive

Line breaks can change when a font loads or the container resizes. With a current GSAP version that supports responsive splitting, use `autoSplit: true` and create the animation in `onSplit()`:

```js
SplitText.create(".headline", {
  type: "lines, words",
  autoSplit: true,
  onSplit(self) {
    return gsap.from(self.lines, {
      y: 20,
      opacity: 0,
      duration: 0.5,
      stagger: 0.08
    });
  }
});
```

Returning the animation lets SplitText manage it when the text is split again. Check the current documentation for version-specific features. SplitText modifies markup; use its `revert()` method during cleanup when you need to restore the original HTML.

## 3. Replace text with TextPlugin

TextPlugin changes an element's text over the course of a tween:

```js
import { TextPlugin } from "gsap/TextPlugin";
gsap.registerPlugin(TextPlugin);

gsap.to(".status-label", {
  duration: 1.2,
  text: "Your profile is ready",
  ease: "none"
});
```

By default, characters change over time; the plugin supports options for other text behavior. Do not animate critical instructions in a way that makes them unavailable while the user needs them. For important status changes, update accessible text appropriately and consider an `aria-live` region.

## 4. Keep the original content meaningful

A page heading should still have useful text if animation is disabled. SplitText's current accessibility behavior can add labeling to split content, but verify the output with a screen reader and inspect the rendered markup. Avoid splitting SVG `<text>` nodes; SplitText is intended for HTML text.

## Exercises

1. What does `split.words` contain?
2. Why should you create the animation inside `onSplit()` when `autoSplit` is enabled?
3. Which plugin replaces text over a tween?
4. What should you do with a SplitText instance during cleanup?
5. Why should essential instructions not depend on a slow text reveal?

## Challenge

Animate a short headline word by word, and make the layout responsive. Use `autoSplit` and `onSplit` for line-based motion. Add a separate status message using TextPlugin, and confirm the original heading remains meaningful to assistive technology.

## Answers

1. An array of DOM elements created for each word.
2. The plugin may recreate line or word elements after reflow; the callback ensures the animation targets the fresh elements.
3. TextPlugin.
4. Call `split.revert()` or let the containing context handle cleanup.
5. Users must be able to access important information without waiting for or seeing decorative motion.

## Further reading

- [SplitText documentation](https://gsap.com/docs/v3/Plugins/SplitText/)
- [TextPlugin documentation](https://gsap.com/docs/v3/Plugins/TextPlugin/)
- [GSAP accessibility guidance](https://gsap.com/resources/a11y/)
