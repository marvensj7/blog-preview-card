# Frontend Mentor - Blog Preview Card Solution

This is a solution to the [Blog preview card challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/blog-preview-card-ckPaj01IcS). Frontend Mentor challenges help you improve your coding skills by building realistic projects.

## Table of Contents

- [Overview](#overview)
  - [The Challenge](#the-challenge)
- [My Process](#my-process)
  - [Built With](#built-with)
  - [What I Learned](#what-i-learned)
  - [AI Collaboration](#ai-collaboration)
- [Author](#author)

## Overview

### The Challenge

The goal was to build out a blog preview card matching the design across screen sizes, including hover and focus states for all interactive elements on the page.

## My Process

### Built With

- Semantic HTML5 markup
- CSS Flexbox
- Google Fonts (Figtree)
- Hover and focus states for interactive elements
- Mobile-first, responsive layout

### What I Learned

The new focus of this challenge was interactive states. I wrapped the card title in an anchor tag so it could actually receive focus, then styled the hover and focus states together so mouse and keyboard users get identical feedback:

```css
.card__title a:hover,
.card__title a:focus {
  color: hsl(47, 88%, 63%);
  cursor: pointer;
}
```

I also learned how to recreate the design's flat, offset shadow using a zero blur radius, which keeps the shadow a crisp solid block instead of a soft fade:

```css
box-shadow: 8px 8px 0 hsl(0, 0%, 7%);
```

### AI Collaboration

I used Claude as a mentor to work through this challenge checkpoint by checkpoint — HTML structure, then CSS with the interactive states, then the Git and submission workflow. Each part was explained in cause-and-effect terms so I understood why it worked before moving on, which helped me retain the concepts rather than just copying code.

## Author

- GitHub - [@marvensj7](https://github.com/marvensj7)
- Frontend Mentor - [@marvensj7](https://www.frontendmentor.io/profile/marvensj7)