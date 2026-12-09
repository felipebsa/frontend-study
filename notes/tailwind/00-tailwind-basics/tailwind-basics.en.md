# Tailwind basics

Notes from a 1 hour video, written as answers to questions.

---

## Utility classes

### What is Tailwind and how is it different from plain CSS?

Tailwind gives me **utility classes**, so I style things straight in the HTML and I don't need a separate CSS file. It makes styling a lot faster. This approach is called **utility-first**.

### Spacing and size scales

There are two scales to keep in mind. Numbers are for spacing, and each unit is 0.25rem. T-shirt sizes (`sm`, `md`, `lg`, `xl`) are used for text, shadows, max widths and breakpoints.

### Padding or margin?

**Padding** is the space inside the element, between the content and the border. **Margin** is the space outside, between the border and the elements around it.

With just `p` or `m` the space applies to all four sides. The letter `x` means horizontal and `y` means vertical, so `px-4` is horizontal padding and `py-2` is vertical padding.

### Can I use the CDN on a real site?

The CDN is good for prototypes and for testing, but it is heavy and not meant for production. For a real deploy, the build step checks my files and keeps only the classes I actually used, so the final CSS is small.

### My goal

I want to understand how Tailwind works so I can read it and edit it. I don't need to memorize every class.

---

## Layout with flex and grid

### Flex or grid?

**Flex** works in one direction, a row or a column. **Grid** works in two directions at the same time, like a table.

### How do I center something on the screen?

It works with flex or grid. With flex I use the two center classes, one for each direction (`justify-center` and `items-center`). With grid there is a shortcut, `place-items-center`.

The container also needs a height, like `min-h-screen`, because without it there is nothing to center vertically inside.

I don't remember all the exact class names yet.

---

## Responsive prefixes and states

### How do I change a color on hover?

I don't remember the exact syntax, but the idea is simple. A class is a property and a value, and a **variant** goes in front of it with a colon. `hover:` is the variant for hover, and the same idea works for `focus:`, `md:` and others.

### How does responsive design work?

I don't write media queries. The prefix does that for me. Tailwind is **mobile first**: a class without a prefix applies to every screen size, and a prefix like `md:` applies from that size up.

For 1 column on mobile and 3 on desktop, I set the columns for the phone first and override them with a prefix for bigger screens.

---

## Config and design tokens

### What if I need a value that doesn't exist?

For a value I only use once, I put it in brackets. For something I want to reuse, I create it in the theme with `@theme` in the CSS, and then it works as a normal class.

In Tailwind v3 this was done in `tailwind.config.js`, so older tutorials show that.

---

## Reusing styles in components

### Is the HTML too cluttered with classes?

Yes, I end up with a lot of classes in each element. In a framework I can fix it with **components**, so the classes are written only once.

I don't mind it much, because styling has less logic than back-end code. For me it is also easier than plain CSS, which took me a lot of lines.

---

## Dark mode and theming

### How does dark mode work?

I didn't know this one, so I looked it up. It is a variant called `dark:`, and it goes in front of the class like the other variants.

By default it follows the dark mode setting of the user's system. If I want a manual toggle, I need to configure it.
