# Chapter 009: Easing and Motion Feel

## Learning goals

You will explain easing, compare linear and eased motion, choose an ease that matches a task, and use the same duration with different motion curves.

## 1. What easing changes

A tween has a duration and a progress value. Easing shapes how that progress changes over time. With linear motion, the value advances at a constant rate. An ease can accelerate at the start, slow at the end, or do both.

```js
gsap.to(".box", { x: 220, duration: 1, ease: "none" });
```

Compare with:

```js
gsap.to(".box", { x: 220, duration: 1, ease: "power2.out" });
```

Both tweens take one second and reach the same destination. Their movement feels different because the second one slows as it arrives.

## 2. Common ease forms

Many eases support forms such as `.in`, `.out`, and `.inOut`:

- `power2.in`: starts gently and accelerates.
- `power2.out`: starts quickly and decelerates.
- `power2.inOut`: accelerates, then decelerates.
- `sine.inOut`: a smooth, gentle curve.
- `back.out(1.5)`: moves slightly past the end and settles back.
- `bounce.out`: bounces as it reaches the end.

GSAP's default ease is `power1.out`. Naming the ease explicitly can make your intent clearer to a reader. Avoid bounce or overshoot effects for every control; use them when that character is useful.

## 3. Match the curve to the interaction

- A small tooltip often benefits from a quick start and gentle finish.
- A continuously scroll-linked value often uses `ease: "none"` so it tracks scroll progress directly.
- A playful success illustration may use a bounce or back ease.
- A page transition may use an in-out ease to soften both ends.

The list is a starting point, not a rule. Preview the result and ask whether the motion supports the content.

## 4. Compare eases fairly

To compare two eases, keep target, distance, and duration the same. Restart the animation from the same state before each comparison. Otherwise you may think the ease changed when the actual starting value changed.

```js
const button = document.querySelector("button");
button?.addEventListener("click", () => {
  gsap.fromTo(".box", { x: 0 }, { x: 220, duration: 1, ease: "power2.inOut" });
});
```

Use the official ease visualizer to explore available names and curves. It is easier to learn by watching the curve and the element together than by memorizing a long list.

## 5. Custom easing

For a curve that needs a precise feel, GSAP offers custom ease tooling through its easing resources and plugins. Start with built-in eases. A custom curve adds complexity and should solve a real motion-design need.

## Exercises

1. Which ease moves at a constant rate?
2. How can two tweens have the same duration but feel different?
3. Which is a reasonable first choice for an element that should slow as it arrives: `power2.in` or `power2.out`?
4. Why should you reset a target to the same starting position before comparing two eases?

## Challenge

Make three cards travel the same distance over the same duration. Give them `none`, `power2.out`, and `bounce.out` respectively. Add labels under the cards naming the ease. Compare their arrival and decide which one is best for a calm product interface.

## Answers

1. `"none"`.
2. Their progress changes at different rates over time even though their total duration and destination match.
3. `power2.out`.
4. Otherwise the start values differ, so the comparison is not controlled.

**Challenge example:**

```js
gsap.to(".card-linear", { x: 100, duration: 1, ease: "none" });
gsap.to(".card-soft", { x: 100, duration: 1, ease: "power2.out" });
gsap.to(".card-bounce", { x: 100, duration: 1, ease: "bounce.out" });
```

## Further reading

- [GSAP eases](https://gsap.com/docs/v3/Eases/)
- [GSAP ease visualizer](https://gsap.com/docs/v3/Eases/)
