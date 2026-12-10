# Chapter 004: Animation Targets and Selectors

## Learning goals

You will choose animation targets using CSS selector strings, DOM element references, and arrays. You will learn how to check that a selector actually found something before investigating more complicated animation code.

## 1. A target is the thing GSAP changes

The first argument to a GSAP method identifies what to animate. It can be a selector string, a DOM element, a collection of elements, or (for non-DOM animation) an ordinary JavaScript object.

```js
gsap.to(".card", { y: -12, duration: 0.3 });
```

The string `.card` is a CSS selector. GSAP finds the elements that match it. A selector can be a class such as `.card`, an id such as `#hero`, or an element name such as `button`.

## 2. Animate an element reference

You can use browser selection methods and pass the result directly:

```js
const title = document.querySelector("h1");

if (title) {
  gsap.from(title, {
    y: 20,
    opacity: 0,
    duration: 0.6
  });
}
```

`querySelector()` returns the first matching element or `null`. The `if` check avoids passing `null` to an animation when the page does not contain a heading. If you expect more than one match, use `querySelectorAll()`:

```js
const cards = document.querySelectorAll(".card");
gsap.from(cards, { y: 24, opacity: 0, duration: 0.5 });
```

A NodeList from `querySelectorAll()` can be used as a target collection.

## 3. Use an array of explicit elements

When code already has references, pass those references in an array:

```js
const title = document.querySelector("h1");
const button = document.querySelector("button");
const targets = [title, button].filter(Boolean);

gsap.from(targets, { opacity: 0, y: 16, duration: 0.5 });
```

Filtering removes missing values. Use this approach when targets come from different places or are selected conditionally.

## 4. Match the selector to the HTML

For this markup:

```html
<h1 id="welcome">Welcome</h1>
<div class="card">Card one</div>
<div class="card">Card two</div>
```

These selectors mean different things:

```js
gsap.to("#welcome", { opacity: 1 }); // one element with this id
gsap.to(".card", { y: 10 });        // every element with this class
gsap.to("h1", { rotation: 1 });     // every h1 element
```

CSS selector rules still apply. A missing dot in `.card`, a misspelled class, or an id that differs by capitalization may select nothing.

## 5. Check a selector during debugging

When an animation appears not to run, test the selector in the console:

```js
console.log(document.querySelectorAll(".card").length);
```

If the result is `0`, fix the HTML, selector, or timing before changing the tween. If your JavaScript runs before the markup is created, move the module script after the markup or wait for the page to be ready. In component frameworks, use the framework's element references and lifecycle patterns; a later chapter covers React.

## Exercises

1. Which selector targets every element with class `menu-item`?
2. What does `document.querySelector(".missing")` return when nothing matches?
3. Change this code so it safely animates a possibly missing `h1`: `gsap.to(document.querySelector("h1"), { y: 20 })`.
4. How can you check whether `.card` matches any elements?

## Challenge

Create three list items with class `feature`. Animate all of them upward and fade them in. Verify the target count in the browser console. Then change the selector so it only targets the second item, and verify the other two remain still.

## Answers

1. `.menu-item`.
2. `null`.
3. Store the result and check it: `const heading = document.querySelector("h1"); if (heading) gsap.to(heading, { y: 20 });`.
4. Log `document.querySelectorAll(".card").length`; a positive number means matches were found.

**Challenge example:**

```js
const features = document.querySelectorAll(".feature");
console.log(features.length);
gsap.from(features, { y: 20, opacity: 0, duration: 0.5 });

const secondFeature = document.querySelector(".feature:nth-child(2)");
if (secondFeature) {
  gsap.to(secondFeature, { scale: 1.05, duration: 0.3 });
}
```

The last tween is a separate effect; remove it if the task is to animate only the second item instead of all three.

## Further reading

- [GSAP target syntax](https://gsap.com/docs/v3/GSAP/gsap.to/)
- [MDN: `querySelectorAll()`](https://developer.mozilla.org/en-US/docs/Web/API/Document/querySelectorAll)
