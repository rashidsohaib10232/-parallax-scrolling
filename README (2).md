# Rise – A Parallax Climb

An interactive parallax scrolling page made for the Techfest IIT Bombay College Ambassador web-development task. Scroll from a sunset valley, up through the clouds and balloons, and into space.

## Features
- Five sections where background and foreground layers move at different speeds, which creates depth.
- Each element gets a `data-speed` (and optionally `data-x` and `data-rot`). The script animates only `transform`, so scrolling stays smooth.
- The sky colour changes from sunset to day to dusk to space as you scroll.
- A live altitude counter climbs to 100,000 m, which is the edge of space.
- Smooth scrolling with Lenis, and a "Back to the valley" button.
- Responsive, with fewer stars on small screens. Parallax and smooth scroll are turned off when the user prefers reduced motion.

## Tech
HTML, CSS, vanilla JavaScript, GSAP + ScrollTrigger and Lenis, all loaded from a CDN. All artwork is inline SVG and CSS. No build step.

## Run
Open `index.html` with a local server, for example VS Code Live Server. An internet connection is needed for the CDN libraries.
