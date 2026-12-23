# hijinx coming soon

The page that held the door before [hijinx.studio](https://hijinx.studio) opened.

**[See the page](https://hijinxcomingsoon.vercel.app)** · Made by [Lucie Oken](https://www.linkedin.com/in/lucieoken/)

![The words Coming soon in a wide typewriter font over rippling purple waves](docs/readme/coming-soon.jpg)

## The idea

A holding page with a mood instead of a construction sign. It says who, what and how to stay in touch, and lets a slow background video do the rest. It has since been replaced by the full site and stays here as a record.

## How it works

- One of three looping videos plays behind the text: an ASCII landscape, an aura or a ripple.
- Visitors can send an email or leave their address on the waitlist.

**One interesting thing:** the background is picked at random on each visit, so two people can open the same link and see different pages.

## How it's made

React and Vite. The waitlist uses Netlify Forms, so sign-ups are only collected when the page is hosted on Netlify.

## Run it

```bash
npm install
npm run dev
```

The videos are in `public/`, and the `VIDEOS` list in `src/App.jsx` decides which ones play.
