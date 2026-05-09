# Mobile Phone Mockup

A pure HTML/CSS/JS interactive mobile phone mockup. Zero dependencies. Drop into any webpage or Oxygen code block.

## Features

- Realistic phone shell (notch, side buttons, rounded screen)
- Scrollable inner screen — drag, mouse wheel, or touch
- Scroll indicator with bouncing arrow (auto-hides on scroll)
- ICE Emergency button with pulsing red glow animation
- Confirmation modal before revealing sensitive info
- Emergency contacts, medical info and home address sections
- Back to profile navigation
- 15% smaller on mobile so page scroll stays accessible

## Usage

### Standalone
Open `index.html` directly in any browser.

### Embed in a webpage
Copy everything between `<style>...</style>` and `<script>...</script>` (inclusive) into your page. No external dependencies required.

### Oxygen Builder (WordPress)
Paste the contents of `index.html` into a Code Block element. The phone renders self-contained.

## Customisation

| Thing to change | Where |
|---|---|
| Handler name / dog name | `.lbl span` content in HTML |
| Dog / handler photos | Replace emoji with `<img>` tags inside `.dog-photo` / `.handler-photo` |
| Registration number | `.reg-num` in HTML |
| Emergency numbers | `onclick="showCall('...')"` on `.e-phone` buttons |
| Medical condition | `.m-cond` content |
| Home address | `.m-addr` content |
| Brand colours | CSS variables at top of `<style>` |
| Phone size on mobile | `transform:scale(0.85)` in `@media(max-width:767px)` |

## Built with

- Pure HTML5 / CSS3 / Vanilla JS
- No frameworks, no build step, no npm
- Works in all modern browsers

## Licence

MIT — use freely in commercial and personal projects.
