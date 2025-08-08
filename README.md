# Frontend Mentor - Testimonials grid section solution

This is a solution to the [Testimonials grid section challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/testimonials-grid-section-Nnw6J7Un7). Frontend Mentor challenges help you improve your coding skills by building realistic projects. 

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

**Note: Delete this note and update the table of contents based on what sections you keep.**

## Overview

### The challenge

Users should be able to:

- View the optimal layout for the site depending on their device's screen size

### Screenshot

Below are screenshots for the desktop, tab and mobile views respectively:

![](./screenshots/solution.png) 
 

### Links

- Solution URL: [Add solution URL here](https://your-solution-url.com)
- Live Site URL: [Add live site URL here](https://your-live-site-url.com)

## My process

### Built with

- Semantic HTML5 markup
- CSS custom properties
- Flexbox
- CSS Grid
- Mobile-first workflow
- Visual Studio Code - [VSCode](https://code.visualstudio.com)

### What I learned

With this challenge, I learn't how to use grid display and grid column and row:

```css 
.testimonials-grid {
    display: grid;
    grid-template-columns: repeat(1fr, 3);
    gap: 1rem;
}

#card-5 {
    grid-column: 1 / 4;
    grid-row: 3;
}
```

I also learn't how to utilise media queries to implement breakpoints for responsive transition between screen sizes

```css
@media (min-width: 695px) { ... }

@media (min-width: 1024px) { ... }
```

### Continued development

Areas I'll like to focus on is mastering responsiveness through understanding and creatively applying the following:
- CSS grids
- CSS flexbox
- Scalable units such as rem and %
- CSS variables and functions

### Useful resources

- [Optimistic Web](https://youtube.com/@optimisticweb) - A youtube channel that offers creative ways to understand and use CSS.
- [Zach Gollwitzer](https://youtube.com/@zachgoll) -  Zach's youtube channel has tons of tutorials, where he teaching the basics of web development and then some.
- [Google Fonts](https://fonts.googleapis.com) - Google's public font library


## Author

- Frontend Mentor Profile - [@danielbriggz](https://www.frontendmentor.io/profile/danielbriggz)
- Twitter - [@danielbriggz](https://www.x.com/yourusername)


## Acknowledgments

I would like to thank [@zachgoll](https://www.frontendmentor.io/profile/zachgoll) for his patient tutorials.
