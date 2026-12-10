# Chapter 014: Use Timeline Labels and Nested Timelines

## Learning goals

You will name important moments in a timeline, place multiple tweens at a label, and build a reusable child timeline for a related group of animations.

## 1. Give a moment a name

A label is a named point in a timeline. Add one with `addLabel()`:

```js
const hero = gsap.timeline();
hero.addLabel("content");
hero.from(".title", { y: 20, opacity: 0, duration: 0.5 });
hero.from(".copy", { y: 12, opacity: 0, duration: 0.4 }, "content");
```

Labels make sequences easier to understand than many unexplained numbers. You can set a label at a specific time:

```js
hero.addLabel("cta", 1.2);
hero.from(".button", { scale: 0.9, opacity: 0, duration: 0.3 }, "cta");
```

A label can also be positioned relative to another label, such as `"content+=0.4"`. Check the timeline position documentation for supported expressions.

## 2. Align several actions at one label

If several elements should start at the same moment, use the same label for their tweens:

```js
const scene = gsap.timeline();
scene.addLabel("reveal");
scene.from(".heading", { opacity: 0, duration: 0.5 }, "reveal");
scene.from(".image", { x: 30, opacity: 0, duration: 0.6 }, "reveal");
```

The tweens start together, but each keeps its own duration and destination.

## 3. Build a child timeline

A child timeline can group the animation for one component or part of a scene. Return it from a function so another timeline can place it:

```js
function makeCardIntro(target) {
  return gsap.timeline()
    .from(`${target} .icon`, { scale: 0.8, opacity: 0, duration: 0.3 })
    .from(`${target} .title`, { y: 12, opacity: 0, duration: 0.4 }, "-=0.1");
}

const pageIntro = gsap.timeline();
pageIntro.add(makeCardIntro(".card-one"));
pageIntro.add(makeCardIntro(".card-two"), "-=0.2");
```

The parent coordinates the child timelines. Nesting helps separate component details from page-level sequencing. Keep the nesting understandable; deeply nested timelines are difficult to inspect.

## 4. Timeline structure as choreography

Use labels for meaningful phases such as `"intro"`, `"details"`, and `"finish"`. Use a child timeline for a reusable component. Use a simple position string when an overlap is local and obvious. This gives the code a readable structure without turning every small tween into a function.

## Exercises

1. What is a timeline label?
2. How do you start two tweens at the same named moment?
3. What should a helper function return if a parent timeline will coordinate its animation?
4. Name one reason to avoid deeply nested timelines.

## Challenge

Create a timeline with labels `"intro"` and `"details"`. At `"intro"`, animate a title and icon together. At `"details"`, animate a paragraph and a button together. Put the icon and title choreography in a child timeline and add it to the parent.

## Answers

1. A named point in a timeline that other animations can reference.
2. Give both tweens the same label as their position parameter.
3. A GSAP timeline containing the helper's tweens.
4. Deep nesting makes timing and debugging harder to follow.

**Challenge example:**

```js
function headingMotion() {
  return gsap.timeline()
    .from(".title", { y: 18, opacity: 0, duration: 0.5 })
    .from(".icon", { scale: 0.8, opacity: 0, duration: 0.3 }, "<");
}

const page = gsap.timeline();
page.addLabel("intro");
page.add(headingMotion(), "intro");
page.addLabel("details", "intro+=0.6");
page.from(".paragraph", { opacity: 0, duration: 0.4 }, "details");
page.from(".button", { y: 10, opacity: 0, duration: 0.3 }, "details");
```

## Further reading

- [GSAP Timeline methods](https://gsap.com/docs/v3/GSAP/Timeline/)
- [Timeline `addLabel()`](https://gsap.com/docs/v3/GSAP/Timeline/addLabel())
- [Timeline `add()`](https://gsap.com/docs/v3/GSAP/Timeline/add())
