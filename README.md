# Frontend Mentor - Social links profile solution

This is a solution to the [Social links profile challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/social-links-profile-UG32l9m6dQ). Frontend Mentor challenges help you improve your coding skills by building realistic projects.

## Table of contents

- [Overview](#overview)
  - [The challenge](#the-challenge)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
  - [Continued development](#continued-development)
  - [Useful resources](#useful-resources)
- [Author](#author)
- [Acknowledgments](#acknowledgments)

## Overview

### The challenge

Users should be able to:
- See hover and focus states for all interactive elements on the page

### Screenshot

![Screenshot](./assets/images/screenshot.png)

### Links

- Solution URL: https://www.frontendmentor.io/solutions/social-links-profile--_WGFN62L6
- Live Site URL: https://hilmisalsabilla.github.io/social-links-profile/

## My process

### Built with

- Semantic HTML5 markup and landmark elements
- CSS custom properties (design tokens)
- CSS Grid for the links list
- Mobile-first, responsive layout
- Accessible focus styles with `:focus-visible`

### What I learned

- Using semantic structure (article, header, nav) improves accessibility and readability.
- Keeping design tokens in `:root` makes theming and maintenance easier.
- Explicit focus states matter for keyboard users.

Some snippets I’m happy with:

```html
<nav aria-label="Social links">
  <ul class="links">
    <li><a class="btn" href="#" target="_blank" rel="noreferrer noopener">GitHub</a></li>
    <li><a class="btn" href="#" target="_blank" rel="noreferrer noopener">Frontend Mentor</a></li>
    <li><a class="btn" href="#" target="_blank" rel="noreferrer noopener">LinkedIn</a></li>
    <li><a class="btn" href="#" target="_blank" rel="noreferrer noopener">Twitter</a></li>
    <li><a class="btn" href="#" target="_blank" rel="noreferrer noopener">Instagram</a></li>
  </ul>
</nav>
```

```css
:root {
  --green: hsl(75, 94%, 57%);
  --white: hsl(0, 0%, 100%);
  --gray-700: hsl(0, 0%, 20%);
  --gray-800: hsl(0, 0%, 12%);
  --gray-900: hsl(0, 0%, 8%);
}
```

### Continued development

- Explore container queries to fine-tune spacing on very large screens.
- Add a light theme and `prefers-color-scheme` support.
- Consider turning the link list into a small component library with variants and icons.
- `prefers-reduced-motion` support

### Useful resources

- MDN – :focus-visible explained: https://developer.mozilla.org/en-US/docs/Web/CSS/:focus-visible
- WebAIM Contrast Checker: https://webaim.org/resources/contrastchecker/
- MDN – CSS Custom Properties: https://developer.mozilla.org/en-US/docs/Web/CSS/Using_CSS_custom_properties
- MDN – CSS Grid Layout: https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_grid_layout
- CSS-Tricks – Prefers-Reduced-Motion: https://css-tricks.com/introduction-reduced-motion-media-query/

## Author

- GitHub – https://github.com/HilmiSalsabilla
- Frontend Mentor – https://www.frontendmentor.io/profile/HilmiSalsabilla

## Acknowledgments

Thanks to the Frontend Mentor community for inspiration and helpful feedback on accessibility and CSS patterns.