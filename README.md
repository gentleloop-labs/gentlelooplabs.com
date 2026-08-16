# gentlelooplabs.com

Studio website for [Gentleloop Labs](https://gentlelooplabs.com) — a small group making mobile companions for mental health.

Built with [SvelteKit](https://svelte.dev/). The page is static.

The palette follows the official mark: sage leaf `#789c79`, slate ring `#323843`, paper field.

## Run it

```sh
npm install
npm run dev
```

```sh
npm run check
npm run build
npm run preview
```

On Vercel, the project must publish the static `build/` folder (`vercel.json` sets this). Leave the framework preset blank / Other, not the SvelteKit preset, or Vercel will look for adapter-vercel output that this repo does not produce.

## Logo

The served mark is [`static/logo.png`](static/logo.png) (transparent). The original file is [`logo.png`](logo.png) at the repo root.

Favicons are generated from the same mark: `static/favicon.png` and `static/apple-touch-icon.png`.

## Tone

The work is named, but shipping status is not. Patterns is the room you can walk into. Glowe and Kindling are present without a countdown or a “coming soon” banner.
