# Frontend Mentor - Four card feature section solution

This is a solution to the [Four card feature section challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/four-card-feature-section-weK1eFYK). Frontend Mentor challenges help you improve your coding skills by building realistic projects. 

## Table of contents

- [Overview](#overview)
  - [The challenge](#the-challenge)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
  - [Continued development](#continued-development)
  - [AI Collaboration](#ai-collaboration)
- [Author](#author)

## Overview

### The challenge

Users should be able to:

- View the optimal layout for the site depending on their device's screen size

### Links

- Solution URL: [Add solution URL here]
- Live Site URL: [Add live site URL here]

## My process

### Built with

- Semantic HTML5 markup
- CSS custom properties
- Flexbox
- CSS Grid
- Mobile-first workflow

### What I learned

Working on this challenge helped me solidify my understanding of responsive design. I learned how to choose the right layout tool for the job: using Flexbox for straightforward, one-dimensional alignment (like the mobile view) and switching to CSS Grid for a two-dimensional layout on desktop screens.

Understanding how to make elements span multiple rows using `grid-row` while keeping them centered was a great breakthrough:

```css
.card-supervisor {
    grid-row: 1 / 3;
    grid-column: 1;
    align-self: center;
}
.cards-container {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    grid-template-rows: repeat(2, 1fr);
    gap: 3rem;
}
```

### Author
- Coded by - Pham Truc Quynh
- Frontend Mentor - @CodyPhamQuynh