# A Little Christmas Date for You ♡

A small, interactive Christmas invitation I made for my girlfriend: a day date in Tagaytay, wrapped up like a digital present.

**Live page:** https://yourusername.github.io/christmas-date/

## What's inside

- A wrapped gift intro you tap to open
- Falling snow, twinkling string lights, and a Christmas tree line
- Date details and a timeline of the day
- A "date reveal" section that keeps the date a secret, or switches to a live countdown once a date is set
- A short letter
- A "Will you go on this Christmas date with me?" RSVP with a Yes button and a playful No button
- A soft music-box version of "Jingle Bells" (public domain), made in the browser with the Web Audio API and muted by default

## Built with

Plain HTML, CSS, and JavaScript in a single `index.html` file. No frameworks, libraries, images, or audio files.

- Mobile-first and responsive
- Keyboard-friendly, with visible focus states
- Respects the system "Reduce Motion" setting by toning down movement

## Customizing

Everything is in `index.html`.

| What | Where |
| --- | --- |
| Text on the page | Edit it directly in the HTML sections |
| The date | Set `EVENT_DATE` at the top of the `<script>`, e.g. `"2026-12-27T07:00:00+08:00"` |
| "No" button lines | `NO_LINES` in the script |
| "Peek anyway" lines | `PEEK_LINES` in the script |
| Colors | CSS variables in `:root` |

## Running it locally

Download `index.html` and open it in any browser. Nothing needs to be installed.

## Deploying

This repo uses GitHub Pages: **Settings → Pages → Deploy from a branch → `main` / root**.

## License

[MIT](LICENSE)
