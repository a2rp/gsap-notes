# Chapter 003: Set Up a Plain HTML or Vite Project

## Learning goals

You will create a tiny page, load JavaScript in the right order, add GSAP to a Vite starter, and confirm that the browser can find and animate an element.

## Option A: Start with plain HTML

Create a folder containing `index.html`, `style.css`, and `app.js`:

```text
gsap-practice/
  index.html
  style.css
  app.js
```

Add an element to `index.html` and load your script as a module near the end of the body:

```html
<main>
  <h1>My first animation</h1>
  <div class="box">Hello</div>
</main>
<script type="module" src="./app.js"></script>
```

A module script lets the file use `import`. Install GSAP in the project folder using the package manager, then import it in `app.js`:

```js
import { gsap } from "gsap";

gsap.to(".box", { x: 140, duration: 0.8 });
```

Many browsers restrict bare package imports when opening an HTML file directly from disk. If the browser says it cannot resolve `gsap`, run the page through a development server such as Vite instead of double-clicking the file. A traditional script-tag setup is another option for a small demo; load GSAP before `app.js` and use the current script URLs shown by the official GSAP installer.

## Option B: Use a Vite starter

From a terminal, create a vanilla JavaScript starter, install its packages, add GSAP, and start the development server:

```bash
npm create vite@latest gsap-practice -- --template vanilla
cd gsap-practice
npm install
npm install gsap
npm run dev
```

Open the local address printed by Vite. A starter project usually has an `index.html` file and a JavaScript entry such as `src/main.js`. Keep the starter's module script reference and put the GSAP import in the JavaScript entry:

```js
import { gsap } from "gsap";
import "./style.css";

gsap.from(".box", {
  y: 30,
  opacity: 0,
  duration: 0.7,
  ease: "power2.out"
});
```

If you use different filenames, adjust the import and HTML references to match them. A file path must point to a real file with the same spelling and capitalization.

## Add a visible target

Put a matching target in the page and give it enough size and contrast to see:

```html
<div class="box">GSAP</div>
```

```css
.box {
  display: grid;
  place-items: center;
  width: 120px;
  height: 80px;
  border-radius: 12px;
  background: rebeccapurple;
  color: white;
}
```

After saving, the development server usually reloads the page. Open the browser developer console if the animation does not appear. A working page should show the box, load without JavaScript errors, and move it when the tween starts.

## A simple verification checklist

- The terminal is inside the project folder containing `package.json`.
- `gsap` is installed in that project, not in an unrelated parent folder.
- The HTML has an element matching the selector used in JavaScript.
- The browser is using the development server address printed by Vite.
- The console has no import or selector errors.

## Exercises

1. Name the three files in the plain HTML project structure above.
2. Why can opening `index.html` directly fail with an npm import?
3. Change the target selector from `.box` to `h1`. What must be true for that to work?
4. How do you find the development server address after running `npm run dev`?

## Challenge

Create a page with two cards and a button. Install GSAP, import it from the app's JavaScript entry, and animate the first card when the page loads. Confirm the second card stays still. If you use Vite, build and run the page through the server rather than opening the HTML from disk.

## Answers

1. `index.html`, `style.css`, and `app.js`.
2. A browser opened from disk may not know how to resolve bare package names such as `gsap`; a development server and bundler resolve package imports.
3. The page must contain an `h1` when the GSAP code runs, and the selector must match it.
4. Vite prints it in the terminal after `npm run dev`; open that address in a browser.

**Challenge example:**

```js
import { gsap } from "gsap";

gsap.from(".card:first-child", {
  y: 24,
  opacity: 0,
  duration: 0.6
});
```

## Further reading

- [GSAP installation guide](https://gsap.com/docs/v3/Installation/)
- [Vite guide](https://vite.dev/guide/)
