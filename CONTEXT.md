# choisey.github.io — context

## Purpose
Personal sandbox site of a software developer (GitHub user `choisey`). A landing page made of large realistic photos and animation, with almost no text.

## Hosting
- Production: GitHub Pages (static files only, no server-side code, no `.htaccess`).
- Local dev: nginx, `/etc/nginx/sites-enabled/choisey.github.io`, server names `choisey.github.io.localhost` and `choisey.com.localhost`, root `/var/www/choi-www/choisey.github.io`, `try_files $uri $uri/ =404`, hidden files denied.
- Test locally at `http://choisey.github.io.localhost/`.

## Files
- `index.html`: the whole page, with inline CSS and JS. There's no build step.
- `img/*.jpg`: photos resized to 1920px on the long side, JPEG quality 72, progressive (each ~120–310 KB). All are from Unsplash (Unsplash License, attribution not required). Source ids:
  - `earth.jpg`: photo-1451187580459-43490279c0fa (Earth at night from orbit)
  - `board.jpg`: photo-1518770660439-4636190af475 (circuit board close-up)
  - `servers.jpg`: photo-1558494949-ef010cbdcc31 (server racks with cables)
  - `laptop.jpg`: photo-1555066931-4365d14bab8c (laptop with code, dark)
  - `screens.jpg`: photo-1504639725590-34d0984388bd (monitors with code, seen through glasses)
  - `circuit.jpg`: photo-1550751827-4bd374c3f58b (glowing circuit-board glass)
  - `cables.jpg`: photo-1544197150-b99a580bb7a8 (patch panel, blue ethernet cables)
  - Download URL: `https://images.unsplash.com/photo-<id>?w=2000&q=75&fm=jpg&fit=crop`

## Look
- Dark background `#05070a`, text `#f2f5f7`, accent mint `#7cf3c4` (`--accent`).
- Fonts from Google Fonts: **Space Grotesk** 300/700 for headings and **JetBrains Mono** 400 for the terminal line and footer.
- `<title>`: `choisey · sandbox`. Meta description: "Personal sandbox of a software developer."

## Layout and exact copy
1. **Hero** (full viewport, `100svh`):
   - Background slideshow of `earth`, `board`, `servers` and `laptop`, in that order.
   - Overlays: a radial vignette (transparent center, `rgba(0,0,0,.65)` at the edges), a top-to-bottom dark gradient that ends at `rgba(5,7,10,.9)`, and faint scanlines (1px lines every 3px at 18% opacity).
   - Centered `h1` "choisey": weight 700, `clamp(4rem, 17vw, 15rem)`, letter-spacing −0.04em, large soft text-shadow.
   - Under it, a mint monospace terminal line with a grey `$ ` prompt and a blinking block cursor. It types and deletes these phrases in a loop: `./sandbox`, `make && ./run`, `epoll · threads · i/o`, `git commit -m "try again"`.
   - Bottom center: 4 slide-progress bars (3rem × 3px). Clicking a bar jumps to that slide.
   - Bottom right: a mouse-shaped scroll cue that links to `#p1` (smooth scroll). It is hidden at ≤600px width.
2. **Three panels** (each full viewport): a parallax photo with a single centered word in Space Grotesk 300, letter-spacing .3em, `clamp(2.5rem, 10vw, 8rem)`:
   - `screens.jpg`: "build"
   - `circuit.jpg`: "break"
   - `cables.jpg`: "re**peat**" ("peat" is bold and mint)
   - A gradient fades each panel into the page background at its top and bottom.
3. **Footer**: a link to `https://github.com/choisey` (text `github.com/choisey`), then `© <current year>` (set by JS). Monospace, .85rem, 50% white. The link turns mint on hover.

## Animation and tuning
- **Slides:** each lasts 7000 ms with a 2 s opacity crossfade. Ken Burns runs over 9 s: odd slides zoom from scale 1.02 to 1.16 while drifting (−2%, −1.5%), and even slides run the reverse (`kenburns2`). When a slide changes, the animation restarts via a reflow (`offsetWidth`). The progress bar fills with `scaleX` over the same `--dur`.
- **Title letters:** JS wraps each letter in a span. Each letter rises from blur(18px), translateY .3em and opacity 0 over 1.2 s, staggered 0.15 s + 0.08 s × index.
- **Terminal line:** fades in at 1.4 s. Typing takes 85 ms per character and deleting 35 ms. It holds 2200 ms when a phrase is complete and pauses 400 ms between phrases.
- **Mouse parallax:** the hero slide container (inset −4%) shifts by up to ±12px horizontally and ±8px vertically, opposite to the pointer, with a 0.6 s ease-out.
- **Scroll parallax:** each panel's background (130% tall, top −15%) moves by `translateY(k × 12%) scale(1.05)`, where k is the panel center's offset from the viewport center divided by the viewport height. Updates are throttled with requestAnimationFrame.
- **Panel words:** an IntersectionObserver (threshold .35) toggles the `.in` class. The word goes from opacity 0, translateY 60px, scale .96 and blur 10px to its normal state over 1.2 s. It replays each time the panel enters the viewport.
- **`prefers-reduced-motion`:** turns off Ken Burns, the letter rise, the cursor blink, the cue animation and both parallax effects. Slides still change, and words still appear without a transition.

## Decisions
- Keep text minimal: only the name, the terminal phrases, the three panel words and the footer.
- Self-host photos rather than hotlinking Unsplash.
- No contact form or other controls beyond the slide bars, the scroll cue and the GitHub link.

## Open issues
- None.
