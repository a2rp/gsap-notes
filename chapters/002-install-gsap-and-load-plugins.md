# Chapter 002: Install GSAP and Load Plugins

## Learning goals

You will install GSAP in a JavaScript project, import the core, load an optional plugin, register it, and diagnose common setup errors.

## 1. Choose how your page loads JavaScript

Most projects use one of these approaches:

- **A package manager and a build tool** such as npm with Vite. This is a good choice for learning modern JavaScript modules and for larger sites.
- **A script tag** in a plain HTML page. This is useful for small demos and CodePen-style experiments.

Use one method at a time. Do not load the same library both from npm and from a script tag in the same page.

## 2. Install from npm

In the terminal, move into your project folder and install the package:

```bash
npm install gsap
```

Then import GSAP in a JavaScript module:

```js
import { gsap } from "gsap";

gsap.to(".box", {
  x: 120,
  duration: 0.8,
  ease: "power2.out"
});
```

The exact place for this code depends on the project. In Vite, it can go in `src/main.js`. The page must contain an element that matches `.box` when the code runs.

## 3. Load and register a plugin

A plugin provides a feature beyond the core. For example, ScrollTrigger connects animations to scrolling. Import the plugin and register it before using it:

```js
import { gsap } from "gsap";
import { ScrollTrigger } from "gsap/ScrollTrigger";

gsap.registerPlugin(ScrollTrigger);

gsap.to(".box", {
  x: 200,
  duration: 1,
  scrollTrigger: ".box"
});
```

Registration tells GSAP about the plugin and helps bundlers preserve it during tree-shaking. Register once near the top of your app, before animations use the plugin. Registering a plugin more than once is safe, but normally unnecessary.

Import only the plugins the project needs. That keeps the code easier to understand and can help avoid loading unused features. Check the current official installation page for supported import paths and available plugins.

## 4. Use a script tag for a small page

A plain HTML page can load the library scripts before your own script. For a plugin, load the core first and the plugin second, then register it from your JavaScript. Use the current URLs from the official GSAP install helper; avoid copying an old CDN URL from an outdated tutorial.

```html
<!-- In a plain HTML experiment, add the current GSAP core script first. -->
<!-- If needed, load the plugin script after the core script. -->
<script src="path-to-gsap-core.js"></script>
<script src="path-to-plugin.js"></script>
<script src="app.js"></script>
```

The comments above are placeholders, not real URLs. In a module-based application, prefer npm imports instead of these script tags.

## 5. Common setup errors

| Message or symptom | What to check |
| --- | --- |
| `gsap is not defined` | Did the core load? Is the import present? Does your script run after the library? |
| `Failed to resolve import` | Is `gsap` installed in this project? Check that the terminal is in the folder containing `package.json`. |
| `ScrollTrigger is not defined` | Import the plugin from the package and register it before use. |
| Animation runs in a demo but not after building | Confirm the plugin is imported and registered, and check the build output and browser console. |
| Two versions appear to run | Remove duplicate script/package loading and use one consistent installation path. |

The GSAP package and API can evolve. When an import fails, compare your code with the official installation instructions for your current tool and version rather than guessing a path.

## Exercises

1. Write the npm command that adds GSAP to the current project.
2. Why should the core load before a plugin when using script tags?
3. Add a ScrollTrigger import and registration to a module-based project.
4. Diagnose this snippet: it imports ScrollTrigger but does not call `gsap.registerPlugin(ScrollTrigger)`. What should be added?

## Challenge

Create a small JavaScript project, install GSAP, and animate an element with class `.card`. Then import and register ScrollTrigger, and make a second element animate when it enters the viewport. Keep all imports at the top of the module.

## Answers

1. `npm install gsap`.
2. The plugin extends the GSAP core, so the core must exist before the plugin attaches to it.
3. Use `import { gsap } from "gsap";`, `import { ScrollTrigger } from "gsap/ScrollTrigger";`, then `gsap.registerPlugin(ScrollTrigger);`.
4. Add `gsap.registerPlugin(ScrollTrigger);` after both imports and before creating a tween that uses it.

**Challenge example:**

```js
import { gsap } from "gsap";
import { ScrollTrigger } from "gsap/ScrollTrigger";

gsap.registerPlugin(ScrollTrigger);
gsap.to(".card", { y: -20, duration: 0.5, ease: "power2.out" });
gsap.from(".reveal", {
  opacity: 0,
  y: 30,
  duration: 0.7,
  scrollTrigger: ".reveal"
});
```

## Further reading

- [Official GSAP installation guide](https://gsap.com/docs/v3/Installation/)
- [GSAP plugin overview](https://gsap.com/docs/v3/Plugins/)
