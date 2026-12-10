# Chapter 039: Capstone — Build an Interactive Landing Page

## Learning goals

You will combine project setup, tweens, timelines, stagger, ScrollTrigger, responsive CSS, and reduced-motion support into a small landing page.

## Project brief

Build a page for a fictional design studio. It needs a clear heading, a call-to-action link, three service cards, and an about section. Motion should guide attention without delaying access to content. Native anchor links must work even if JavaScript is unavailable.

## 1. Create the project

```bash
npm create vite@latest motion-studio -- --template vanilla
cd motion-studio
npm install
npm install gsap
npm run dev
```

Use the local address printed in the terminal. Keep the project files small:

```text
motion-studio/
  index.html
  src/
    main.js
    style.css
```

## 2. Add semantic HTML

Replace the starter page with a simple document structure:

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <meta name="description" content="Independent design studio for clear digital products." />
    <title>Northstar Studio</title>
  </head>
  <body>
    <header class="hero">
      <nav aria-label="Main navigation">
        <a href="#top" class="brand">Northstar</a>
        <a href="#services">Services</a>
      </nav>
      <main id="top" class="hero-content">
        <p class="eyebrow">Independent digital studio</p>
        <h1 class="hero-title">Make the next idea clear.</h1>
        <p class="hero-copy">We design thoughtful products for people and teams.</p>
        <a class="button" href="#services">Explore our services</a>
      </main>
    </header>

    <section id="services" class="services" aria-labelledby="services-title">
      <h2 id="services-title">What we do</h2>
      <div class="cards">
        <article class="card"><h3>Product design</h3><p>Turn complex workflows into clear experiences.</p></article>
        <article class="card"><h3>Design systems</h3><p>Build reusable foundations for growing teams.</p></article>
        <article class="card"><h3>Prototyping</h3><p>Explore ideas before investing in a full build.</p></article>
      </div>
    </section>

    <section class="about" aria-labelledby="about-title">
      <h2 id="about-title">Thoughtful work, built together.</h2>
      <p>We partner with teams to make useful digital products.</p>
    </section>
    <script type="module" src="/src/main.js"></script>
  </body>
</html>
```

The links use actual destinations. The page remains readable without animation.

## 3. Add responsive styling

```css
:root { font-family: system-ui, sans-serif; color: #172033; background: #f7f8fb; }
* { box-sizing: border-box; }
body { margin: 0; }
.hero { min-height: 80vh; padding: 1.5rem clamp(1rem, 5vw, 5rem); background: #e7edff; }
nav { display: flex; justify-content: space-between; gap: 1rem; }
nav a { color: inherit; }
.brand { font-weight: 700; }
.hero-content { max-width: 46rem; padding: clamp(4rem, 12vh, 8rem) 0; }
.hero-title { max-width: 12ch; font-size: clamp(3rem, 8vw, 6.5rem); line-height: 0.98; }
.hero-copy { max-width: 36rem; font-size: 1.25rem; }
.button { display: inline-block; padding: 0.8rem 1rem; border-radius: 0.6rem; background: #253d9a; color: white; text-decoration: none; }
.button:focus-visible, a:focus-visible { outline: 3px solid #e35b31; outline-offset: 4px; }
.services, .about { padding: 5rem clamp(1rem, 5vw, 5rem); }
.cards { display: grid; grid-template-columns: repeat(3, minmax(0, 1fr)); gap: 1rem; }
.card { padding: 1.5rem; border-radius: 1rem; background: white; box-shadow: 0 0.5rem 2rem #17203312; }
@media (max-width: 700px) { .cards { grid-template-columns: 1fr; } }
@media (prefers-reduced-motion: reduce) { html { scroll-behavior: auto; } }
```

## 4. Add the GSAP motion

```js
import { gsap } from "gsap";
import { ScrollTrigger } from "gsap/ScrollTrigger";
import "./style.css";

gsap.registerPlugin(ScrollTrigger);

const mm = gsap.matchMedia();
mm.add("(prefers-reduced-motion: no-preference)", () => {
  const intro = gsap.timeline({ defaults: { ease: "power2.out" } });
  intro
    .from(".eyebrow", { y: 12, opacity: 0, duration: 0.35 })
    .from(".hero-title", { y: 24, opacity: 0, duration: 0.65 }, "-=0.12")
    .from(".hero-copy", { y: 14, opacity: 0, duration: 0.45 }, "-=0.2")
    .from(".button", { scale: 0.96, opacity: 0, duration: 0.3 }, "-=0.1");

  gsap.utils.toArray(".card").forEach((card) => {
    gsap.from(card, {
      y: 24,
      opacity: 0,
      duration: 0.5,
      scrollTrigger: { trigger: card, start: "top 88%", once: true }
    });
  });
});
```

The timeline gives the hero a short entrance. Each card has its own trigger. When reduced motion is requested, this handler does not create the decorative motion; the content remains visible in its normal layout.

## 5. Check the result

- Resize from a wide viewport to a narrow one and confirm cards remain readable.
- Test the Services link with the keyboard and confirm its focus indicator is visible.
- Scroll through each card and check that its animation runs once.
- Enable the operating system's reduced-motion setting and reload; the page should remain complete and usable.
- Check the console for import, selector, and plugin errors.

## Exercises

1. Which parts of the page use a timeline?
2. Why does each card receive its own ScrollTrigger?
3. What happens when the reduced-motion query matches?
4. How can you navigate to Services without JavaScript?
5. What should you inspect if the cards stay invisible?

## Challenge

Add a project showcase section with a native anchor link. Use Flip to switch its cards between grid and list layouts. Respect reduced motion, update the control's semantic state, and verify that the static layout still works if the animation library fails to load.

## Answers

1. The hero's eyebrow, heading, copy, and button are sequenced in one intro timeline.
2. Each card should reveal when that particular card reaches its own start point.
3. The `no-preference` handler does not run, so the page stays in its static state.
4. Use the anchor `href="#services"`.
5. Confirm GSAP loaded, the selector matches, the trigger can be reached, and CSS did not hide the card.

## Further reading

- [GSAP and Vite setup](https://gsap.com/docs/v3/Installation/)
- [ScrollTrigger](https://gsap.com/docs/v3/Plugins/ScrollTrigger/)
- [GSAP accessibility](https://gsap.com/resources/a11y/)
- [Vite guide](https://vite.dev/guide/)
