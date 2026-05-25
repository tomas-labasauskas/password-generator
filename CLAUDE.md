# Password Generator — CLAUDE.md

## Project Overview

A lightweight, static password generator web app built with vanilla HTML/CSS/JS. Branded for Cybernews. No build system, no dependencies, no framework.

**Live URL:** https://www.labasauskas.com/password-generator/

## File Structure

```
password-generator/
├── index.html          # Single-page app markup
├── pass-gen.js         # All JavaScript logic (~53 lines)
├── styles/
│   ├── _pass-gen.scss  # All styles (component SCSS, 267 lines)
│   ├── style.scss      # Root SCSS entry (just imports _pass-gen)
│   ├── style.css       # Compiled output — edit _pass-gen.scss, not this
│   └── style.css.map   # Source map
├── img/
│   ├── cb_logo.svg     # Cybernews header logo
│   ├── favicon.jpg     # Page favicon
│   ├── reload.png      # Reload button icon
│   ├── image1.png      # Informational section image
│   └── image2.png      # Informational section image
└── README.md
```

## Architecture

**No build system.** This is pure static HTML/CSS/JS — deploy as-is.

- `index.html` loads `pass-gen.js` at the end of `<body>`
- On page load, `generatePassword()` runs automatically
- Character sets are constructed from checked checkboxes; random chars picked via `Math.random()`
- Password length is hardcoded to **20 characters** (`pass-gen.js:14`)
- Copy uses the browser `navigator.clipboard.writeText()` API

## Styling

- Write styles in `styles/_pass-gen.scss`, not in `style.css`
- Compile SCSS to CSS with: `sass styles/style.scss styles/style.css`
- Responsive breakpoints: 1195px, 1000px, 830px, 680px, 420px
- Color palette:
  - Background/header dark: `#111111`
  - Accent green (copy button): `#09a858`
  - Body text gray: `#7a7a7a`
  - Link/secondary gray: `#9e9fa4`

## Key DOM IDs / Classes

| Selector        | Element                        |
|-----------------|--------------------------------|
| `#password-inp` | Password output text field     |
| `#reload-btn`   | Regenerate button              |
| `.copy-pass`    | Copy to clipboard button       |
| `#lowercase`    | Lowercase checkbox             |
| `#uppercase`    | Uppercase checkbox             |
| `#symbols`      | Symbols checkbox               |
| `#numbers`      | Numbers checkbox               |

## Common Tasks

### Add a new character set option
1. Add a checkbox in `index.html` (follow pattern of existing checkboxes)
2. Add the charset string and selector in `generatePassword()` in `pass-gen.js`

### Change password length
Edit the hardcoded `20` in `pass-gen.js:14`.

### Change styling
Edit `styles/_pass-gen.scss`, then recompile:
```
sass styles/style.scss styles/style.css
```

### Deploy
Copy all files to the web server. No build step required.

## No Tests / No Linter

There is currently no test suite, no ESLint, no Prettier, and no package.json. When adding these, initialize with:
```
npm init -y
npm install --save-dev sass eslint prettier
```

## Security Notes

- Password generation uses `Math.random()` which is **not cryptographically secure**. For a security upgrade, replace with `crypto.getRandomValues()` from the Web Crypto API.
- Meta tags include `noindex, nofollow` — intentional, do not remove.
