# Chapter 017: Animate SVG Elements and Attributes

## Learning goals

You will identify SVG elements as GSAP targets, animate their visual properties and attributes, and keep the SVG accessible while adding motion.

## 1. SVG is part of the page

SVG is a vector format for shapes and illustrations. Shapes such as `<circle>`, `<rect>`, `<path>`, and `<g>` can be selected and animated just like HTML elements.

```html
<svg viewBox="0 0 240 120" role="img" aria-labelledby="scene-title">
  <title id="scene-title">A circle moving across a small scene</title>
  <circle class="ball" cx="30" cy="60" r="18" fill="tomato" />
</svg>
```

```js
gsap.to(".ball", { x: 150, duration: 1, ease: "power2.inOut" });
```

This animates the circle visually while its SVG coordinates remain part of the SVG document.

## 2. Animate SVG attributes

Some SVG geometry is controlled by attributes such as `cx`, `cy`, `r`, and `stroke-dashoffset`. GSAP's `attr` object animates attributes:

```js
gsap.to(".ball", {
  attr: { cx: 200 },
  duration: 1
});
```

The circle moves by changing its center coordinate. Use `attr` for SVG attributes; use CSS properties or GSAP transform shortcuts when those describe the desired effect more clearly.

## 3. Animate paths and groups

A path can animate its stroke or transform. A group can move multiple child shapes together:

```js
gsap.from(".drawing path", {
  opacity: 0,
  duration: 0.6,
  stagger: 0.1
});

gsap.to(".illustration", {
  rotation: 4,
  transformOrigin: "center center",
  duration: 0.4
});
```

For drawing a path progressively, designers often animate stroke-dash properties. The path needs a stroke and an appropriate dash configuration; the exact setup depends on path length. Test the result at different SVG sizes.

## 4. Maintain viewBox and accessibility

The `viewBox` defines the coordinate system. Changing it can alter what is visible, so prefer animating a shape's coordinates or transforms for ordinary motion. Keep meaningful SVGs labeled with `<title>` and an accessible name. If an SVG is purely decorative, mark it decorative so screen readers do not announce irrelevant detail.

Do not communicate essential information only through shape movement or color. Provide text or another accessible state for the same information.

## 5. Debug SVG animation

- Check that the selector matches a real SVG element.
- Check whether the value belongs in an SVG attribute or a CSS property.
- Confirm that the target is inside the visible `viewBox`.
- Set a visible `stroke` or `fill` so the geometry can be seen.
- If a transform origin looks unexpected, test a simple rotation and verify the SVG's coordinate system.

## Exercises

1. Name two SVG shapes GSAP can target.
2. Which option animates the circle's center coordinate: `x: 100` or `attr: { cx: 100 }`?
3. What does the `viewBox` control?
4. Why should a meaningful SVG have an accessible label?

## Challenge

Draw a simple SVG scene with a sun, a ground line, and a circle. Animate the circle from one side to the other. Then animate the sun's radius or opacity. Label the image for assistive technology and ensure the motion is not the only way to understand the scene.

## Answers

1. Examples include `<circle>`, `<rect>`, `<path>`, and `<g>`.
2. `attr: { cx: 100 }` animates the `cx` attribute; `x` is a transform shortcut.
3. It defines the SVG's coordinate system and visible region.
4. A label helps assistive technology convey meaningful visual content.

**Challenge example:**

```js
gsap.to(".ball", { attr: { cx: 210 }, duration: 1.5, ease: "power1.inOut" });
gsap.to(".sun", { attr: { r: 24 }, duration: 0.5, repeat: 1, yoyo: true });
```

## Further reading

- [GSAP CSSPlugin and SVG](https://gsap.com/docs/v3/GSAP/CorePlugins/CSS/)
- [GSAP AttrPlugin](https://gsap.com/docs/v3/GSAP/CorePlugins/Attributes/)
- [MDN: SVG element reference](https://developer.mozilla.org/en-US/docs/Web/SVG/Element)
