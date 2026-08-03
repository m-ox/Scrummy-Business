# Scrum Random Picker (Astro)

Simple single-page app for scrum speaking order.

## Features

- Add names (comma/newline format)
- Random animated picker
- Moves selected person to done list
- Skip a person by clicking Skip on their row
- Reset done list back into ready list
- Persists state to localStorage

## Local run

1. Install dependencies:

   npm install

2. Start dev server:

   npm run dev

## GitHub Pages deploy

1. Confirm [astro.config.mjs](astro.config.mjs) contains:

   site: 'https://m-ox.github.io'
   base: '/Scrummy-Business'

2. Commit and push your code.
3. Run:

   npm run deploy

This publishes `dist` to the `gh-pages` branch.
