# Chapter 020: GSAP Utility Methods

## Learning goals

You will use GSAP utilities to convert ranges, clamp values, wrap a value around a range, snap to increments, and select targets as an array.

## 1. Why utilities help

Utilities are small helper functions for common value tasks. They are useful when user input, layout size, or animation data must be converted into a safe range. Many utilities can be created once and then reused.

## 2. Map and clamp a value

`mapRange()` converts a value from one range to another. `clamp()` keeps a value within lower and upper limits:

```js
const mapToX = gsap.utils.mapRange(0, 100, 0, 240);
const keepOnScreen = gsap.utils.clamp(0, 240);

const rawX = mapToX(75);         // 180
const safeX = keepOnScreen(rawX); // limited to 0–240
```

You can also pass a value directly to some utility methods. Creating the function once is handy when many events need the same conversion.

## 3. Wrap and snap

`wrap()` cycles through a range. `snap()` rounds to a chosen increment:

```js
const wrapIndex = gsap.utils.wrap(0, 5);
console.log(wrapIndex(6)); // wraps back into the range

const snapToTen = gsap.utils.snap(10);
console.log(snapToTen(27)); // 30
```

Check boundary behavior with small examples before using wrap values for array indexes. For an array of five items, valid indexes are 0 through 4; choose the wrap range to match the values you need.

## 4. Convert selections and make function-based values

`gsap.utils.toArray()` converts a selector or collection to a regular array:

```js
const cards = gsap.utils.toArray(".card");
```

Function-based values can use the target's index and element:

```js
gsap.to(cards, {
  x: (index, element) => index * 24,
  duration: 0.5
});
```

This places each target at a different destination. Function-based values are useful for lists, generated data, and responsive calculations. Keep the function simple and make sure its result has the expected units.

## 5. Respond to pointer position

A range conversion can map pointer coordinates to an animation value:

```js
const mapPointerToX = gsap.utils.mapRange(0, window.innerWidth, 0, 180);
const clampX = gsap.utils.clamp(0, 180);

document.addEventListener("pointermove", (event) => {
  const x = clampX(mapPointerToX(event.clientX));
  gsap.to(".dot", { x, duration: 0.2, overwrite: "auto" });
});
```

This example creates many short tweens, so for a production pointer-follow effect consider reusing an animation or using a quick setter. A later performance chapter explains why. Also handle resize if the mapping should reflect a changed viewport width.

## Exercises

1. What does `clamp(0, 100)` protect against?
2. What result does snapping `27` to increments of `10` produce?
3. What does `gsap.utils.toArray(".card")` return?
4. In a function-based value, what does the first argument represent?

## Challenge

Make five cards move to different horizontal positions based on their index. Then clamp the maximum position so no card goes beyond 200 pixels. Use a utility function instead of repeating the boundary logic.

## Answers

1. It keeps a value between 0 and 100.
2. `30`.
3. A regular JavaScript array containing the matching targets.
4. The target's zero-based index in the target collection.

**Challenge example:**

```js
const cards = gsap.utils.toArray(".card");
const clampX = gsap.utils.clamp(0, 200);

gsap.to(cards, {
  x: (index) => clampX(index * 60),
  duration: 0.5,
  stagger: 0.08
});
```

## Further reading

- [GSAP utility methods](https://gsap.com/docs/v3/GSAP/UtilityMethods/)
- [GSAP `toArray()`](https://gsap.com/docs/v3/GSAP/UtilityMethods/toArray())
