# Frontend Mentor - Four card feature section solution

This is a solution to the [Four card feature section challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/four-card-feature-section-weK1eFYK). Frontend Mentor challenges help you improve your coding skills by building realistic projects.

## Table of contents

- [Overview](#overview)
  - [The challenge](#the-challenge)
  - [Screenshots](#screenshots)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
- [Author](#author)

## Overview

### The challenge

Users should be able to:

- View the optimal layout for the section depending on their device's screen size

### Screenshots

#### Desktop (1440px)

![Desktop view of the four card feature section, with the cards arranged in a diamond layout](./images/screenshot-desktop.jpg)

#### Mobile (375px)

![Mobile view of the four card feature section, with the four cards stacked in a single column](./images/screenshot-mobile.jpg)

## My process

### Built with

- Semantic HTML5 markup
- BEM naming convention
- CSS custom properties
- CSS Grid
- Flexbox
- Mobile-first workflow
- Google Fonts

### What I learned

- BEM (block-element-modifier) keeps every selector to a single class, so specificity stays low.

- A CSS custom property can look different between elements such as cards. Each modifier sets `--accent`, and the shared `.card` rule uses it for the top border:

```css
.card {
  border-top: 4px solid var(--accent);
}

.card--supervisor {
  --accent: var(--cyan);
}
```

- `clamp()` lets the title size adjust responsively between the mobile and desktop sizes without an extra media query.

## Author

- GitHub - [@TeaJosh](https://github.com/TeaJosh)

## Acknowledgments

- Thanks to [Veed's article on the Diamond Card Layout with CSS](https://dev.to/veedjohnson/diamond-card-layout-with-css-3acm) for providing inspiration and an idea of how to create the layout.
- [Coding2Go's CSS Flexbox tutorial](https://www.youtube.com/watch?v=wsTv9y931o8&list=PLXodl3pFhXdRMksBxteU-h_BWIWMyp4fv&index=25) helped me understand and implement the CSS Flexbox.
- [Kevin Powell's BEM naming convention tutorial](https://www.youtube.com/watch?v=SLjHSVwXYq4&list=PLXodl3pFhXdRMksBxteU-h_BWIWMyp4fv&index=24) helped me understand and implement the BEM naming convention.
