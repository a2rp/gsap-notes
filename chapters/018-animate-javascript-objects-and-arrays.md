# Chapter 018: Animate JavaScript Objects and Arrays

## Learning goals

You will animate numbers on a plain JavaScript object, display the changing value, animate multiple objects, and round a value for user-friendly output.

## 1. GSAP can animate data, not only elements

A tween target can be a plain object. GSAP changes its numeric properties over time:

```js
const meter = { value: 0 };

gsap.to(meter, {
  value: 100,
  duration: 2,
  onUpdate: () => console.log(meter.value)
});
```

The object has no visual appearance by itself. The `onUpdate` callback can copy its changing value to a small UI output, a canvas drawing, or another visualization.

## 2. Format a number for display

Use `Math.round()` to turn a changing decimal into an integer for display:

```js
const counter = { value: 0 };
const output = document.querySelector(".count");

gsap.to(counter, {
  value: 250,
  duration: 1.5,
  ease: "power1.out",
  onUpdate: () => {
    if (output) output.textContent = Math.round(counter.value).toString();
  }
});
```

For currency, use `Intl.NumberFormat` instead of manually adding currency symbols or separators:

```js
const money = new Intl.NumberFormat("en-US", {
  style: "currency",
  currency: "USD",
  maximumFractionDigits: 0
});
```

Choose locale and currency that fit your application.

## 3. Animate several objects

Pass an array of objects as targets when each object has the property you want to animate:

```js
const points = [{ x: 0 }, { x: 30 }, { x: 60 }];
gsap.to(points, {
  x: 120,
  duration: 1,
  stagger: 0.1,
  onUpdate: () => console.log(points.map((point) => Math.round(point.x)))
});
```

For DOM elements, the browser displays changes automatically. Plain data objects need your code to render or report the values.

## 4. Keep rendering efficient

`onUpdate` can run many times during the animation. Update only what needs to change. Avoid rebuilding a large DOM tree or making network requests in the callback. In a framework such as React, follow that framework's state and rendering rules; do not silently mutate state objects that the framework expects to own.

If the animated value should affect an element, a direct DOM tween may be simpler. Use a data object when you need the number for a chart, custom canvas drawing, counter, or calculation.

## Exercises

1. What does GSAP change when the target is `{ value: 0 }`?
2. Why does animating a plain object not automatically change the page?
3. What does `Math.round()` do in the counter example?
4. Name one task where a plain object target is useful.

## Challenge

Animate a score from 0 to 1250 over two seconds. Display a rounded, comma-separated value. Keep the updating DOM work limited to one text node and show a final status message when the tween completes.

## Answers

1. The numeric `value` property on the object.
2. A plain object is data; the browser does not automatically render that data into HTML.
3. It converts the current decimal value to the nearest integer for display.
4. Examples: a progress counter, a chart value, a canvas coordinate, or a custom meter.

**Challenge example:**

```js
const score = { value: 0 };
const output = document.querySelector(".score");
const status = document.querySelector(".status");
const formatter = new Intl.NumberFormat("en-US");

gsap.to(score, {
  value: 1250,
  duration: 2,
  onUpdate: () => {
    if (output) output.textContent = formatter.format(Math.round(score.value));
  },
  onComplete: () => {
    if (status) status.textContent = "Score loaded";
  }
});
```

## Further reading

- [GSAP Tween](https://gsap.com/docs/v3/GSAP/Tween/)
- [GSAP `to()` method](https://gsap.com/docs/v3/GSAP/gsap.to/)
- [MDN: `Intl.NumberFormat`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl/NumberFormat)
