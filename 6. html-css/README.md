# HTML & CSS

## Overview

Master modern HTML and CSS to build beautiful, accessible, and responsive websites. This module covers everything from fundamentals to advanced techniques including modern CSS features, accessibility, and frameworks.

**Time:** 15-18 hours

---

## Why HTML & CSS Matter

**HTML & CSS are the foundation of the web:**
- ✅ Every website uses HTML/CSS
- ✅ First impression matters (design)
- ✅ Responsive design is essential (mobile-first)
- ✅ Accessibility is a requirement
- ✅ SEO depends on semantic HTML
- ✅ Modern CSS is powerful (variables, grid, flexbox)

**Without solid HTML/CSS:**
- ❌ Poor user experience
- ❌ Accessibility issues
- ❌ Not mobile-friendly
- ❌ Slow loading times
- ❌ Difficult to maintain

---

## Module Contents

### 1. HTML & CSS Basics
- HTML structure and elements
- CSS selectors and specificity
- Box model
- Typography
- Colors and backgrounds

### 2. Responsive Web Design
- Mobile-first approach
- Media queries
- Flexbox
- CSS Grid
- Responsive images

### 3. Modern CSS ⭐ NEW
- CSS Custom Properties (variables)
- CSS Grid advanced patterns
- Modern layout techniques
- CSS functions (calc, clamp, min, max)
- Transitions and animations

### 4. CSS Frameworks
- Tailwind CSS (utility-first)
- Bootstrap basics
- When to use frameworks
- Customization

### 5. Accessibility (a11y) ⭐ NEW
- Semantic HTML
- ARIA attributes
- Keyboard navigation
- Screen readers
- Color contrast
- Alt text best practices

### 6. CSS Architecture ⭐ NEW
- BEM methodology
- CSS organization
- Naming conventions
- Scoped styles
- CSS-in-JS concepts

### 7. Performance ⭐ NEW
- CSS optimization
- Critical CSS
- Loading strategies
- Render-blocking CSS
- Image optimization

### 8. Standard Design Practices
- Design principles
- Layout patterns
- Color theory
- Typography rules

### 9. Projects
- Green Tree (existing)
- Portfolio Website (existing)
- E-commerce Layout (existing)
- Accessible Dashboard ⭐ NEW

---

## Learning Path

**Complete Beginner:**
1. HTML & CSS Basics
2. Responsive Web Design
3. Practice: Build simple pages
4. Modern CSS
5. Accessibility
6. Projects

**Have HTML/CSS Experience:**
1. Modern CSS (Grid, variables, functions)
2. Accessibility (a11y)
3. CSS Architecture (BEM)
4. CSS Frameworks (Tailwind)
5. Performance Optimization
6. Advanced Projects

---

## Key Technologies

- **HTML5**: Semantic elements, forms, accessibility
- **CSS3**: Flexbox, Grid, animations, custom properties
- **Responsive Design**: Mobile-first, media queries
- **Accessibility**: ARIA, semantic HTML, keyboard navigation
- **Frameworks**: Tailwind CSS, Bootstrap
- **Tools**: Browser DevTools, Lighthouse

---

## Prerequisites

**You should be comfortable with:**
- Basic computer skills
- Text editor usage
- Web browser usage

**No programming experience required!**

---

## Tools You'll Need

- **Browser**: Chrome, Firefox, or Edge (with DevTools)
- **Code Editor**: VS Code (recommended)
- **Extensions**:
  - Live Server
  - Prettier
  - Auto Rename Tag
  - CSS Peek

---

## Success Metrics

By the end of this module, you should be able to:

- [ ] Write semantic HTML
- [ ] Create responsive layouts with Flexbox and Grid
- [ ] Use CSS custom properties (variables)
- [ ] Build accessible websites (WCAG AA)
- [ ] Implement responsive design (mobile-first)
- [ ] Use modern CSS features
- [ ] Optimize CSS performance
- [ ] Use Tailwind CSS effectively
- [ ] Follow CSS architecture best practices
- [ ] Build complete responsive websites

---

## Estimated Timeline

- **HTML & CSS Basics:** 2-3 hours
- **Responsive Web Design:** 3-4 hours
- **Modern CSS:** 2-3 hours
- **CSS Frameworks:** 2-3 hours
- **Accessibility:** 2-3 hours
- **CSS Architecture:** 1-2 hours
- **Performance:** 1-2 hours
- **Projects:** 3-4 hours
- **Total:** 15-18 hours

---

## Common Pitfalls

### 1. Not Using Semantic HTML

```html
<!-- ❌ Bad - Meaningless divs -->
<div class="header">
  <div class="nav">
    <div class="nav-item">Home</div>
  </div>
</div>

<!-- ✅ Good - Semantic elements -->
<header>
  <nav>
    <a href="/">Home</a>
  </nav>
</header>
```

### 2. Forgetting Mobile-First

```css
/* ❌ Bad - Desktop first */
.container {
  width: 1200px; /* Breaks on mobile! */
}

@media (max-width: 768px) {
  .container {
    width: 100%;
  }
}

/* ✅ Good - Mobile first */
.container {
  width: 100%; /* Works everywhere */
}

@media (min-width: 768px) {
  .container {
    max-width: 1200px;
  }
}
```

### 3. Not Testing Accessibility

```html
<!-- ❌ Bad - No alt text -->
<img src="logo.png">

<!-- ✅ Good - Descriptive alt text -->
<img src="logo.png" alt="Company Logo">

<!-- ❌ Bad - Non-semantic button -->
<div onclick="submit()">Submit</div>

<!-- ✅ Good - Proper button -->
<button type="submit">Submit</button>
```

### 4. Inline Styles Everywhere

```html
<!-- ❌ Bad - Inline styles -->
<div style="color: red; font-size: 20px; margin: 10px;">
  Text
</div>

<!-- ✅ Good - CSS classes -->
<div class="error-text">
  Text
</div>
```

```css
.error-text {
  color: red;
  font-size: 20px;
  margin: 10px;
}
```

---

## Best Practices

✅ **Use semantic HTML** - `<header>`, `<nav>`, `<main>`, `<article>`, `<section>`, `<footer>`
✅ **Mobile-first approach** - Design for mobile, enhance for desktop
✅ **Accessible by default** - Alt text, ARIA labels, keyboard navigation
✅ **Modern CSS** - Use Flexbox/Grid instead of floats
✅ **CSS variables** - Reusable design tokens
✅ **BEM naming** - `.block__element--modifier`
✅ **Validate HTML** - Use W3C Validator
✅ **Test responsiveness** - Use DevTools device toolbar
✅ **Optimize images** - WebP format, lazy loading
✅ **Minimize CSS** - Remove unused styles

---

## CSS Architecture Comparison

### Traditional CSS
```css
.button {
  background: blue;
  color: white;
  padding: 10px 20px;
}

.button-large {
  padding: 15px 30px;
  font-size: 18px;
}
```

### BEM Methodology
```css
.button {
  background: blue;
  color: white;
  padding: 10px 20px;
}

.button--large {
  padding: 15px 30px;
  font-size: 18px;
}
```

### Utility-First (Tailwind)
```html
<button class="bg-blue-500 text-white px-5 py-2 rounded">
  Button
</button>
```

---

## Responsive Design Checklist

- [ ] Test on mobile devices (320px, 375px, 414px)
- [ ] Test on tablets (768px, 1024px)
- [ ] Test on desktop (1280px, 1920px)
- [ ] Use relative units (rem, %, vw, vh)
- [ ] Implement responsive images
- [ ] Touch-friendly buttons (min 44x44px)
- [ ] Readable text (min 16px)
- [ ] Test with browser zoom (200%, 400%)

---

## Accessibility Checklist

- [ ] Use semantic HTML elements
- [ ] Add alt text to all images
- [ ] Ensure sufficient color contrast (4.5:1 for text)
- [ ] Support keyboard navigation
- [ ] Add ARIA labels where needed
- [ ] Test with screen reader
- [ ] Use focus indicators
- [ ] Avoid flashing content (seizure risk)
- [ ] Provide captions for videos
- [ ] Test with Lighthouse accessibility audit

---

## Resources

### Learning
- MDN Web Docs (comprehensive reference)
- CSS-Tricks (guides and articles)
- web.dev (Google's web development guides)
- A11y Project (accessibility resources)

### Tools
- Can I Use (browser support)
- WebAIM Contrast Checker (color contrast)
- W3C HTML Validator
- Lighthouse (Chrome DevTools)

### Practice
- Frontend Mentor (real-world challenges)
- CSS Battle (CSS challenges)
- 100 Days CSS (daily challenges)

---

## Let's Get Started!

Begin with **HTML & CSS Basics** if you're new, or jump to **Modern CSS** if you have experience!

**Remember:** Great design starts with solid HTML and CSS fundamentals. Master these skills and you'll be able to build anything on the web!
