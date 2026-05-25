# Password Generator

A lightweight static password generator web app built with vanilla HTML, CSS (SCSS), and JavaScript. No frameworks, no dependencies.

**Live:** https://www.labasauskas.com/password-generator/

## Features

- Generates 20-character passwords on page load
- Configurable character sets: lowercase, uppercase, numbers, symbols
- One-click copy to clipboard
- Fully responsive design (mobile → desktop)

## Development

No build step for HTML/JS. For styling, edit `styles/_pass-gen.scss` and compile:

```bash
sass styles/style.scss styles/style.css
```

## Deploy

Copy all files to any static web host. No server-side code required.
