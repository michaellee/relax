# Relax

A CSS utility library based (loosely) on the 8-point grid and visual rhythm. It ain't perfect, but relax, it's just CSS.

It's one plain CSS file with no build step. Copy `css/relax.css` into your project and link it:

```html
<link rel="stylesheet" href="/css/relax.css">
```

Open `index.html` in a browser to see every class.

## Theming

Redefine any token in your own CSS. Relax sits in a cascade layer, so your CSS wins wherever you load it.

```css
:root {
  --color-blue: rebeccapurple;
  --unit: 0.625rem;
  color-scheme: light; /* turns dark mode off */
}
```

## Browser support

Relax uses cascade layers, `light-dark()` and relative colors, so it needs a browser from about mid-2024 or later.

## Changes from the 2019 Sass version

- The Sass source and the `Nav` styles and script are gone.
- `col1` to `col12` now span CSS grid columns instead of setting float widths. Put them inside `grid cols12`.
- `offset*`, `float-*` and `clearfix` are gone.
- Responsive padding uses a colon like everything else: `sm:p2`, not `sm-p2`.
- `b1` to `b10` now draw a border by themselves, without also needing `b`.
