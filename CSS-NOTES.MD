# 📘 CSS — In-Depth Revision & Interview-Ready Notes

> Covers: Selectors, Box Model, Positioning, Flexbox, Units, Background Images
> Level: Beginner → Intermediate | Interview + Revision Ready

---

## Table of Contents

1. [What is CSS?](#1-what-is-css)
2. [How to Link CSS to HTML](#2-how-to-link-css-to-html)
3. [CSS Selectors](#3-css-selectors)
4. [The Box Model — Margin & Padding](#4-the-box-model--margin--padding)
5. [CSS Units — px vs %](#5-css-units--px-vs-)
6. [Background Images](#6-background-images)
7. [CSS Positioning](#7-css-positioning)
8. [Z-Index & Stacking Context](#8-z-index--stacking-context)
9. [Flexbox Layout](#9-flexbox-layout)
10. [Interview Q&A](#10-interview-qa)
11. [Quick Cheat Sheet](#11-quick-cheat-sheet)

---

## 1. What is CSS?

**CSS (Cascading Style Sheets)** is a stylesheet language used to describe the **presentation** of an HTML document — how elements look on the screen.

### Why "Cascading"?
The word *cascading* refers to the **priority order** in which styles are applied. If multiple rules target the same element, the browser follows a cascade to decide which one wins:

```
Inline styles > Internal <style> tag > External stylesheet > Browser defaults
```

### What CSS Controls
- Colors and backgrounds
- Fonts and text styling
- Spacing (margin, padding)
- Layout (positioning, flexbox, grid)
- Animations and transitions
- Responsiveness

### How CSS Works Internally
CSS parses HTML into a **DOM (Document Object Model)** tree and then applies matching style rules to each node. The result is the **CSSOM (CSS Object Model)**, which the browser uses to render the page visually.

---

## 2. How to Link CSS to HTML

There are **3 ways** to apply CSS:

### a) External Stylesheet (Recommended)
```html
<head>
  <link rel="stylesheet" href="style.css">
</head>
```
- Best for large projects
- Keeps HTML and CSS separate (clean code)
- CSS file is cached by the browser (faster load on revisit)

### b) Internal CSS (Inside `<style>` tag)
```html
<head>
  <style>
    p {
      color: red;
    }
  </style>
</head>
```
- Useful for single-page styling
- Not reusable across multiple pages

### c) Inline CSS (Directly on element)
```html
<p style="color: red;">Hello</p>
```
- Highest specificity
- Hard to maintain; avoid using in large projects

> **Interview Tip:** Always prefer **external stylesheets** for maintainability and separation of concerns.

---

## 3. CSS Selectors

Selectors define **which HTML elements** the CSS rules apply to.

### Types of Selectors

| Selector | Syntax | Targets |
|----------|--------|---------|
| Universal | `*` | All elements |
| Element | `p` | All `<p>` tags |
| Class | `.box` | Elements with `class="box"` |
| ID | `#header` | Element with `id="header"` |
| Attribute | `input[type="text"]` | Inputs of type text |
| Pseudo-class | `a:hover` | Anchor on hover |
| Pseudo-element | `p::first-line` | First line of `<p>` |
| Descendant | `div p` | `<p>` inside `<div>` |
| Child | `div > p` | Direct child `<p>` of `<div>` |
| Adjacent Sibling | `h1 + p` | `<p>` immediately after `<h1>` |

### Specificity — Which Rule Wins?

Specificity is calculated as a **score**:

| Selector Type | Specificity Score |
|---------------|------------------|
| Inline style | 1000 |
| ID selector | 100 |
| Class / Attribute / Pseudo-class | 10 |
| Element / Pseudo-element | 1 |

```css
/* Specificity: 1 (element) */
p { color: black; }

/* Specificity: 10 (class) */
.text { color: blue; }

/* Specificity: 100 (ID) */
#main { color: red; }
```

> **Winner:** The rule with the **highest specificity** wins. If equal, the **last written rule** wins (cascade).

> **Interview Tip:** `!important` overrides all specificity but should be avoided as it makes debugging hard.

---

## 4. The Box Model — Margin & Padding

Every HTML element is a **rectangular box** made up of 4 layers:

```
┌──────────────────────────────┐
│           MARGIN             │  ← Outside the element (transparent)
│  ┌────────────────────────┐  │
│  │        BORDER          │  │  ← The element's boundary line
│  │  ┌──────────────────┐  │  │
│  │  │     PADDING      │  │  │  ← Inside the element, around content
│  │  │  ┌────────────┐  │  │  │
│  │  │  │  CONTENT   │  │  │  │  ← Actual text/image
│  │  │  └────────────┘  │  │  │
│  │  └──────────────────┘  │  │
│  └────────────────────────┘  │
└──────────────────────────────┘
```

### Margin — External Space

```css
/* All sides */
margin: 20px;

/* Top & Bottom | Left & Right */
margin: 10px 20px;

/* Top | Right | Bottom | Left (clockwise) */
margin: 10px 20px 30px 40px;

/* Individual sides */
margin-top: 10px;
margin-right: 20px;
margin-bottom: 30px;
margin-left: 40px;

/* Center an element horizontally */
margin: 0 auto;
```

### Padding — Internal Space

```css
/* All sides */
padding: 20px;

/* Top & Bottom | Left & Right */
padding: 10px 20px;

/* Top | Right | Bottom | Left */
padding: 10px 20px 30px 40px;
```

### Key Differences: Margin vs Padding

| Feature | Margin | Padding |
|---------|--------|---------|
| Location | Outside the border | Inside the border |
| Affects background? | No (transparent) | Yes (shows background color) |
| Collapses? | Yes (vertical margins collapse) | No |
| Clickable area? | No | Yes (part of the element) |
| Use case | Space between elements | Space inside elements |

### Box Sizing

By default, `width` and `height` apply only to the **content area**. Padding and border are added ON TOP.

```css
/* Default behavior */
box-sizing: content-box;

/* Better — width includes padding and border */
box-sizing: border-box;
```

> **Interview Tip:** Always use `box-sizing: border-box` with a universal reset:
```css
* {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}
```

### Margin Collapse
When two vertical margins meet, they **collapse** into one (the larger value wins):

```css
/* These two elements won't have 40px gap — only 20px (the larger value) */
.top    { margin-bottom: 20px; }
.bottom { margin-top: 20px; }
```

> Margin collapse only happens **vertically**, never horizontally.

---

## 5. CSS Units — px vs %

### Absolute Units

| Unit | Description |
|------|-------------|
| `px` | Pixels — fixed size, independent of screen or parent |
| `pt` | Points — mainly for print |
| `cm`, `mm` | Physical measurements (rarely used in web) |

### Relative Units

| Unit | Relative To |
|------|-------------|
| `%` | Parent element's size |
| `em` | Current element's font-size |
| `rem` | Root (`<html>`) element's font-size |
| `vw` | 1% of viewport width |
| `vh` | 1% of viewport height |
| `vmin` | 1% of the smaller viewport dimension |
| `vmax` | 1% of the larger viewport dimension |

### When to Use What

```css
/* Fixed layout (not recommended for responsive design) */
width: 400px;

/* Responsive — 50% of parent container */
width: 50%;

/* Responsive to screen size */
width: 50vw;

/* Font sizing (scalable) */
font-size: 1.5rem;
```

> **Interview Tip:** For responsive design, prefer `%`, `rem`, `vw`, and `vh` over fixed `px`.

---

## 6. Background Images

```css
.hero {
  /* Set the image */
  background-image: url('image.jpg');

  /* Cover entire element, cropping if needed */
  background-size: cover;

  /* Contain entire image without cropping */
  background-size: contain;

  /* Center the image */
  background-position: center;

  /* Other positions */
  background-position: top left;
  background-position: 50% 80%;

  /* Prevent repeating */
  background-repeat: no-repeat;

  /* Fix image on scroll */
  background-attachment: fixed;
}
```

### Shorthand

```css
background: url('image.jpg') center/cover no-repeat;
```

### Multiple Backgrounds

```css
background-image: url('top.png'), url('bottom.jpg');
```

> **Interview Tip:** `background-size: cover` maintains aspect ratio and fills the container. `contain` fits the whole image without cropping.

---

## 7. CSS Positioning

The `position` property controls **how an element is placed** in the document.

### The 5 Position Values

#### 1. `static` (Default)
```css
position: static;
```
- Elements flow in normal document order.
- `top`, `right`, `bottom`, `left` have **no effect**.
- All elements are static by default.

#### 2. `relative`
```css
position: relative;
top: 20px;
left: 30px;
```
- Element is positioned **relative to its own normal position**.
- Still occupies its original space in the document flow.
- Other elements are **not affected** by its movement.
- Acts as a **reference/container** for absolutely positioned children.

```
Normal Position: [BOX]
After relative:         [BOX] shifted 20px down, 30px right
But the original space is still "reserved"
```

#### 3. `absolute`
```css
position: absolute;
top: 0;
right: 0;
```
- Element is **removed from the normal document flow**.
- Its original space is **NOT reserved** — other elements fill in.
- Positioned relative to the nearest **positioned ancestor** (i.e., ancestor with `position` other than `static`).
- If no positioned ancestor exists, it positions relative to the **viewport**.

```
Parent (position: relative)
└── Child (position: absolute; top: 0; right: 0)
    → Child goes to top-right corner of the PARENT
```

#### 4. `fixed`
```css
position: fixed;
top: 0;
width: 100%;
```
- Removed from document flow.
- Positioned relative to the **browser viewport**.
- Stays in the same place **even when scrolling**.
- Used for: sticky navbars, floating buttons, cookie banners.

#### 5. `sticky`
```css
position: sticky;
top: 0;
```
- Behaves like `relative` until the element reaches a scroll threshold, then acts like `fixed`.
- Used for: sticky headers, table of contents sidebars.

### Position Comparison Table

| Property | In Flow? | Relative To | Scrolls With Page? |
|----------|----------|-------------|-------------------|
| `static` | Yes | Normal flow | Yes |
| `relative` | Yes (space reserved) | Itself | Yes |
| `absolute` | No | Nearest positioned ancestor | Yes |
| `fixed` | No | Viewport | No (stays fixed) |
| `sticky` | Yes (until threshold) | Scroll container | Partially |

> **Interview Tip:** For absolute positioning to work relative to a parent, the parent **must** have `position: relative` (or any non-static value).

---

## 8. Z-Index & Stacking Context

When elements overlap, `z-index` controls **which element appears on top**.

```css
.box1 {
  position: relative;
  z-index: 1;   /* Below */
}

.box2 {
  position: absolute;
  z-index: 2;   /* On top */
}
```

### Rules
- Higher `z-index` = closer to the user (on top).
- `z-index` only works on **positioned elements** (`relative`, `absolute`, `fixed`, `sticky`).
- Default `z-index` is `auto` (treated as 0).
- Negative values push elements **behind** others.

> **Interview Tip:** Elements create a new **stacking context** when they have `position + z-index`, `opacity < 1`, `transform`, `filter`, etc.

---

## 9. Flexbox Layout

Flexbox is a **one-dimensional layout model** that distributes space along one axis at a time.

### Enable Flexbox

```css
.container {
  display: flex;
}
```

### The Two Axes

```
Main Axis (default: horizontal →)
────────────────────────────────────→
│  [Item 1]  [Item 2]  [Item 3]     │
↓
Cross Axis (default: vertical ↓)
```

> You can **flip the axes** using `flex-direction`.

### Container Properties

```css
.container {
  display: flex;

  /* Direction of main axis */
  flex-direction: row;            /* Default: left to right */
  flex-direction: row-reverse;    /* Right to left */
  flex-direction: column;         /* Top to bottom */
  flex-direction: column-reverse; /* Bottom to top */

  /* Wrap items to next line if they overflow */
  flex-wrap: nowrap;   /* Default — all in one line */
  flex-wrap: wrap;     /* Wrap to next line */

  /* Align items along MAIN axis */
  justify-content: flex-start;    /* Default */
  justify-content: flex-end;
  justify-content: center;
  justify-content: space-between; /* Equal space BETWEEN items */
  justify-content: space-around;  /* Equal space AROUND items */
  justify-content: space-evenly;  /* Equal space everywhere */

  /* Align items along CROSS axis */
  align-items: stretch;     /* Default — fills container height */
  align-items: flex-start;
  align-items: flex-end;
  align-items: center;
  align-items: baseline;

  /* Align multiple rows along cross axis (when flex-wrap: wrap) */
  align-content: flex-start;
  align-content: center;
  align-content: space-between;
}
```

### Item Properties

```css
.item {
  /* Grow to fill available space */
  flex-grow: 1;   /* 0 = don't grow (default) */

  /* Shrink when space is limited */
  flex-shrink: 1; /* 1 = can shrink (default) */

  /* Base size before grow/shrink */
  flex-basis: 200px;

  /* Shorthand: grow shrink basis */
  flex: 1 1 200px;
  flex: 1; /* Most common — equal distribution */

  /* Override align-items for this specific item */
  align-self: center;

  /* Change visual order without changing HTML */
  order: 2;
}
```

### Common Flexbox Patterns

```css
/* Center an element both horizontally and vertically */
.container {
  display: flex;
  justify-content: center;
  align-items: center;
}

/* Navbar: logo left, links right */
.navbar {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

/* Equal-width columns */
.columns {
  display: flex;
}
.column {
  flex: 1;
}
```

### Flexbox vs Grid

| Feature | Flexbox | Grid |
|---------|---------|------|
| Dimension | 1D (row OR column) | 2D (rows AND columns) |
| Best for | Navigation, toolbars, component-level | Page layout, complex 2D layouts |
| Content flow | Content-driven | Layout-driven |

> **Interview Tip:** Use **Flexbox** for aligning items in a single direction (row/column). Use **CSS Grid** for two-dimensional page layouts.

---

## 10. Interview Q&A

### Q1: What is the difference between `margin` and `padding`?
**A:** Margin creates space **outside** the element's border (between elements), while padding creates space **inside** the border (between content and border). Margin is transparent and can collapse vertically; padding shows the element's background color and never collapses.

---

### Q2: What is the CSS Box Model?
**A:** Every element in CSS is a rectangular box composed of four layers from inside out: **Content → Padding → Border → Margin**. Understanding this model is key to controlling layout and spacing.

---

### Q3: What is the difference between `position: absolute` and `position: relative`?
**A:**
- `relative` — Element stays in the normal document flow (space is reserved) and shifts relative to its own original position.
- `absolute` — Element is removed from the flow (no space reserved) and positioned relative to its nearest non-static positioned ancestor (or the viewport if none).

---

### Q4: How does `z-index` work?
**A:** `z-index` controls the stacking order of positioned elements (non-static). Higher values appear on top. It only works when the element has a `position` value other than `static`.

---

### Q5: What is Flexbox and when would you use it?
**A:** Flexbox is a one-dimensional CSS layout model that distributes space along a main axis (horizontal or vertical) and a cross axis. Use it for aligning items in a row or column — like navbars, card rows, or centering content.

---

### Q6: What is the difference between `justify-content` and `align-items`?
**A:**
- `justify-content` — Aligns flex items along the **main axis** (horizontal by default).
- `align-items` — Aligns flex items along the **cross axis** (vertical by default).

---

### Q7: What does `background-size: cover` do?
**A:** It scales the background image to **cover the entire container**, maintaining the image's aspect ratio. Parts of the image may be cropped. Opposite is `contain`, which fits the whole image without cropping.

---

### Q8: What is the difference between `em` and `rem`?
**A:**
- `em` — Relative to the **current element's** font-size. Can compound (nest) unexpectedly.
- `rem` — Relative to the **root (`<html>`) element's** font-size. More predictable and widely used.

---

### Q9: What is specificity in CSS?
**A:** Specificity is the algorithm browsers use to decide which CSS rule applies when multiple rules target the same element. Inline styles win over IDs, which win over classes, which win over element selectors.

Score order: `Inline (1000) > ID (100) > Class/Attribute (10) > Element (1)`

---

### Q10: What is `box-sizing: border-box` and why use it?
**A:** By default (`content-box`), width and height apply only to the content area — padding and border are added on top, making elements larger than expected. `border-box` includes padding and border in the specified width/height, making layout calculations much more predictable.

---

### Q11: How does `position: sticky` work?
**A:** A sticky element acts as `relative` until its scroll position crosses a defined threshold (e.g., `top: 0`), after which it behaves like `fixed` — sticking to the viewport. Useful for sticky navbars and sidebars.

---

### Q12: What is margin collapse?
**A:** When two adjacent vertical margins meet, they collapse into one — the larger of the two. This only happens vertically (not horizontally) and not when padding, border, or overflow is involved.

---

## 11. Quick Cheat Sheet

```css
/* ===== RESET ===== */
* { box-sizing: border-box; margin: 0; padding: 0; }

/* ===== CENTERING ===== */
/* Horizontal only */
margin: 0 auto;

/* Flexbox center (both axes) */
display: flex;
justify-content: center;
align-items: center;

/* ===== POSITIONING ===== */
position: relative;   /* In flow, reference for children */
position: absolute;   /* Out of flow, relative to parent */
position: fixed;      /* Out of flow, relative to viewport */
position: sticky;     /* In flow, sticks at threshold */

/* ===== FLEXBOX ===== */
display: flex;
flex-direction: row | column;
justify-content: center | space-between | space-around;
align-items: center | flex-start | flex-end;
flex: 1; /* Equal growth */
flex-wrap: wrap;

/* ===== BACKGROUND ===== */
background: url('img.jpg') center/cover no-repeat;

/* ===== UNITS ===== */
px    /* Fixed */
%     /* Relative to parent */
rem   /* Relative to root font-size */
vw/vh /* Relative to viewport */

/* ===== SPECIFICITY ===== */
/* Inline > ID > Class > Element */
/* !important overrides all (use sparingly) */
```

---

> 💡 **Final Revision Tips:**
> - Always use `box-sizing: border-box` in your CSS reset.
> - Understand the **cascade**: Source order, specificity, and inheritance.
> - Flexbox is your best friend for **alignment**; CSS Grid for **page layouts**.
> - For `position: absolute` to work, the **parent must be positioned** (non-static).
> - Practice building real layouts — navbars, cards, hero sections — to internalize these concepts.