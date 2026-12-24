# 06 - Theme and arbitrary values

[Português](README.pt-BR.md)

Practice the two ways of using values that are not in the default scale.

## Part A: theme
Inside the `@theme` block, create 2 colors of your own (for example an olive green and a light tone). Use them as normal classes (`bg-*`, `text-*`, `border-*`).

## Part B: brackets
Use an arbitrary value once, for example an exact section height, a specific width or a one-off color.

## Goal
- Hero takes the full screen height with the content centered.
- Big title, supporting text and a call to action button.
- Everything uses your theme colors.

## Question to answer at the end
When is it better to create a value in the theme, and when is it better to use brackets?

## To review
`@theme`, `--color-*`, `bg-[value]`, `h-screen`, `min-h-*`, `text-*`.

## My answer
Brackets are for a value I will use only once. The theme is for a value I will reuse several times, because then I define it in one place and use it as a normal class everywhere.
