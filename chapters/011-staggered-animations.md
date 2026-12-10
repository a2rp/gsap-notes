# Chapter 011: Create Staggered Animations

## Learning goals

You will animate a group of targets with a small delay between each one, choose the start order, and create a grid-like wave without writing a tween for every element.

## 1. What is a stagger?

A stagger offsets the start time for each target in a group. Instead of every card moving at once, the first begins, then the next, and so on. Add `stagger` to a tween that targets multiple elements:

```js
gsap.from(".card", {
  y: 24,
  opacity: 0,
  duration: 0.45,
  stagger: 0.12
});
```

A numeric stagger is the delay in seconds between each target's start. With a value of `0.12`, each next card starts 0.12 seconds after the previous one. Staggering extends the overall group animation beyond the duration of one card.

## 2. Choose where the sequence starts

A stagger object gives more control. For example, start from the final target:

```js
gsap.from(".card", {
  y: 20,
  opacity: 0,
  duration: 0.4,
  stagger: {
    each: 0.1,
    from: "end"
  }
});
```

Common `from` choices include `"start"`, `"end"`, `"center"`, and `"edges"`. You can also use `"random"` when an intentionally unpredictable order suits the design. Random order is not a good choice if it makes reading or task order confusing.

## 3. Stagger a grid

For items arranged in rows and columns, describe the grid and choose an origin:

```js
gsap.from(".tile", {
  scale: 0.7,
  opacity: 0,
  duration: 0.35,
  stagger: {
    each: 0.06,
    from: "center",
    grid: "auto"
  }
});
```

`grid: "auto"` lets GSAP infer the layout of the targets. Grid staggers can produce a ripple effect from a point or an edge. Check the result at different sizes because the number of columns may change when the layout responds to viewport width.

## 4. Use `amount` or `each`

`each` sets the time gap between neighboring starts. `amount` distributes the starts across a total stagger interval. Choose `each` when the rhythm between items matters; choose `amount` when the entire group should enter within a known time window.

```js
stagger: { amount: 0.6, from: "center" }
```

The precise staggering options are documented in GSAP's stagger guide. Begin with a small number and increase only if the sequence is too compressed to perceive.

## 5. Keep the sequence useful

Staggering can help a person scan related cards, but a long cascade makes a page feel slow. Keep text readable and make sure content is available without waiting for a decorative animation. Use semantic HTML order; a visual stagger should not change reading order for assistive technology.

## Exercises

1. What does `stagger: 0.1` mean for a group of targets?
2. Which `from` value begins with the last target?
3. When should you choose `amount` instead of `each`?
4. Why should a stagger not be used to hide essential content until the animation finishes?

## Challenge

Create six cards in a responsive grid. Animate them from a smaller, transparent state with a wave that begins at the center. Try both `each` and `amount`; choose which feels more consistent when the grid changes from three columns to one column.

## Answers

1. Each next target begins 0.1 seconds after the preceding target.
2. `from: "end"`.
3. When the total time range for the group matters more than the exact gap between starts.
4. People who do not see or run the animation should still be able to read and use the content.

**Challenge example:**

```js
gsap.from(".tile", {
  y: 18,
  scale: 0.96,
  opacity: 0,
  duration: 0.4,
  ease: "power2.out",
  stagger: { amount: 0.5, from: "center", grid: "auto" }
});
```

## Further reading

- [GSAP stagger](https://gsap.com/resources/getting-started/Staggers/)
- [Tween configuration](https://gsap.com/docs/v3/GSAP/Tween/)
