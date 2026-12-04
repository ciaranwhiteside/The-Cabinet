# The Cabinet

I have too many fragrances and could never decide what to wear, so I built a little app to decide for me.

You tell it where you're going, what the weather's like and how loud you want to smell. It picks one bottle from my shelf and tells you why.

**Try it:** https://ciaranwhiteside.github.io/The-Cabinet/

It's set up for my own 11 bottles. Have a nosey, or fork it and fill it with yours.

<p>
  <img src="screenshots/select.png" width="200" alt="Picking an occasion, weather and projection">
  <img src="screenshots/verdict.png" width="200" alt="The verdict: one bottle, a match score and the reasons">
  <img src="screenshots/profile.png" width="200" alt="A bottle's full profile: notes, accords and weather window">
  <img src="screenshots/cabinet.png" width="200" alt="The full collection, sortable">
</p>

![On desktop the choices and the verdict sit side by side](screenshots/desktop.png)

## What's in it

- **The picker:** choose an occasion (office, date, gym, night out…), the weather (cold to hot) and how much projection you want (one spray to beast mode). You get one pick with a match score, the reasons behind it, and the runners-up. It remembers your last picks.
- **The collection:** every bottle with its notes, accords, a little scent-profile chart, the weather it suits and when to wear it.
- **Works offline:** add it to your home screen and it runs like an app, no signal needed.

## How it picks

Each bottle gets a score out of 100. Occasion and weather count the most, then projection, with a small nudge for day or night and for how versatile the bottle is. Heavy sweet stuff loses points in the heat, and loud bottles lose points when you asked for subtle. If two bottles are basically tied, the app says so.

The exact weights are in `WEIGHTS` in `index.html` if you want to tweak them.

## Make your own

No build step and no dependencies. The whole thing is one `index.html`, plus a service worker, a manifest and two icons.

1. Fork it.
2. In `index.html`, find `const F = [ ... ]` and swap my bottles for yours. Each bottle looks like this:

   ```js
   { id:'detour-noir', brand:'Al Haramain', name:'Détour Noir', year:2021,
     family:'Spiced Ambré Fougère', color:'#C79A52', insp:'Parfums de Marly Layton',
     blurb:'One-line summary.', desc:'Longer description.',
     notes:{ top:[...], heart:[...], base:[...] },
     accords:[...],
     fp:[45,70,55,55,40,65],          // Fresh, Sweet, Spicy, Woody, Floral, Amber (0–100)
     proj:4, longevity:8,             // projection 1–5, longevity in hours
     idealTemp:10, tempTol:8,         // best temperature and how far either side it still works (°C)
     heavyHeat:0.5,                   // 0–1, how badly it does in heat
     night:0.6,                       // 0 = daytime, 1 = evening
     versa:0.75, compliment:0.85,     // 0–1
     occ:{ office:3, casual:4, date:5, formal:5, night:4, gym:1, outdoors:3 } }  // 1–5
   ```

3. Turn on GitHub Pages (Settings → Pages → deploy from `main`) and you're done.

Phones that already have it installed pick up page changes on their next visit with signal. If you change the icons or manifest, bump `CACHE` in `sw.js` (`cabinet-v2` → `cabinet-v3`) so those refresh too.

To run it locally, serve the folder with something like `npx serve` or `python -m http.server`. The offline bit only works over http, not when you open the file directly.

## On the data

Notes come from Fragrantica, Parfumo and community reviews (Aug 2026). Projection and longevity are my best read of what people report, so your skin and how much you spray will change them.

## Licence

MIT, so do what you like with it.
