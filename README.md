# Frontend Mentor — QR Code Component Solution

This is a solution to the [QR code component challenge on Frontend Mentor](https://frontendmentor.io). A responsive QR code card component built with semantic HTML5, CSS custom properties (`:root`), Sass (SCSS), Flexbox, and the BEM methodology.

## Demo & Links

- **Live Site URL:** [https://github.io](https://acckerd.github.io/qr-code-component/)
- **Repository URL:** [https://github.com](https://github.com/acckerd/qr-code-component)

## Screenshots

| Desktop (1440px) | Mobile (375px) |
| :---: | :---: |
| ![Desktop version](./img/desktop.png) | ![Mobile version](./img/mobile.png) |

## Built With

- **Semantic HTML5** — clean and accessible markup structure
- **CSS Custom Properties (`:root`)** — design tokens for colors and styling
- **Sass (SCSS)** — nested selectors and modular stylesheet organization
- **Flexbox** — vertical and horizontal alignment of the card component
- **BEM Methodology** — structured and scalable class naming convention
- **Relative Units** — fluid sizing (`rem`, `%`, `max-width`) for seamless adaptation across screen sizes

## What I Learned

One specific challenge I solved during this build was achieving accurate proportions, spacing, and typography from a static design preview without relying on fixed pixel dimensions. Switching to relative units (`rem` and `%`), adding `box-sizing: border-box` so padding wouldn't expand the card beyond `320px`, and using `min-height: 100dvh` with reset `body` margins eliminated unnecessary scrollbars and ensured the card stayed centered on any screen size.

## Continued Development

In future projects, I want to focus on:
- Organizing Sass styles into separate modular partials (such as `_variables.scss` and `_components.scss`) for better scalability.
- Practicing CSS Grid alongside Flexbox for more complex multi-card and page-level layouts.
- Paying closer attention to typography scale and accessibility checks from the very start of development.

## Author

- **GitHub:** [@acckerd](https://github.com)
