# Chapter 008: Animate CSS Properties and Transforms

## Learning goals

You will animate common CSS properties, use GSAP's transform shortcuts, set a transform origin, and choose properties that suit the visual change.

## 1. CSS values GSAP can animate

GSAP can animate many CSS properties on HTML elements. For example, it can transition opacity, color, background color, dimensions, borders, and transforms.

```js
gsap.to(".card", {
  opacity: 0.8,
  backgroundColor: "#f0c9ff",
  borderRadius: "24px",
  duration: 0.5
});
```

When a property's values can be interpreted and interpolated, GSAP can calculate values between the start and end. For complex CSS values, confirm both ends are compatible and test in the browsers your project supports.

## 2. Transform shortcuts

GSAP provides readable shortcuts for common transforms:

```js
gsap.to(".card", {
  x: 40,
  y: -12,
  rotation: 4,
  scale: 1.05,
  duration: 0.3
});
```

- `x` and `y` translate the element horizontally and vertically.
- `rotation` rotates in degrees.
- `scale` changes size around the transform origin.
- `rotationX` and `rotationY` apply 3D rotation where supported.

These are GSAP properties, not CSS property names. GSAP writes the relevant transform for you. They usually keep an element in the same layout slot, unlike changing its width, margin, or document flow position.

## 3. Set the transform origin

The transform origin is the point around which a rotation or scale occurs. A button can scale from its center, while a door-like card can rotate from its left edge.

```js
gsap.to(".card", {
  transformOrigin: "left center",
  rotationY: 18,
  duration: 0.6
});
```

You can also set a transform origin in CSS. Keep it consistent so the animation starts where you expect.

## 4. Choosing between transforms and layout properties

For a common entrance or hover effect, prefer `x`, `y`, `scale`, `rotation`, and `opacity`. They express motion clearly and are often efficient to render. Changing `width`, `height`, or margins can cause layout recalculation because surrounding content may need to move. That does not mean layout properties are forbidden; use them when the layout itself should change, then profile the result.

Example: a visual lift can use `y`, while an expandable accordion may need its measured height to change. The right property depends on the intended behavior.

## 5. Keep CSS and animation states compatible

If CSS applies `transform` and GSAP also animates transform shortcuts, be careful about competing declarations. A later CSS rule or another animation system may overwrite the same transform. Use one clear owner for the animated property and inspect computed styles in browser devtools when values look wrong.

For reduced motion, do not assume that making an animation shorter is always enough. Later chapters explain honoring the user's operating-system preference and preserving an understandable static state.

## Exercises

1. Which GSAP property moves an element vertically?
2. What unit does `rotation: 45` use?
3. What does `transformOrigin: "left center"` change?
4. Which is usually a better first choice for a small visual nudge: `x` or `marginLeft`? Why?

## Challenge

Create a card with an icon. On a button click, rotate the icon by 20 degrees and scale the card to `1.03` over 0.35 seconds. Set the transform origin so the icon rotates around its center. Keep the card's surrounding layout from shifting.

## Answers

1. `y`.
2. Degrees.
3. It sets the point used as the center for transforms such as rotation and scale.
4. `x` is usually a better first choice for a visual nudge because it changes the rendered transform without changing normal layout flow.

**Challenge example:**

```js
gsap.to(".icon", { rotation: 20, transformOrigin: "center center", duration: 0.35 });
gsap.to(".card", { scale: 1.03, duration: 0.35, transformOrigin: "center center" });
```

## Further reading

- [GSAP CSS properties](https://gsap.com/docs/v3/GSAP/CorePlugins/CSS/)
- [GSAP CSSPlugin](https://gsap.com/docs/v3/GSAP/CorePlugins/CSS/)
