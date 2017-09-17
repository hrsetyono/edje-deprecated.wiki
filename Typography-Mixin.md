## Font Faces

```
font-faces($name, $files)
```

Create multiple @font-face declaration.

- `$name` (string) - Font family name
- `$files` (list) - list of font files, weight, and style (path starting from /assets/fonts/)

**EXAMPLE**

```scss
@include font-faces('Droid Sans', (
  ("droid-sans.woff", 400),
  ("droid-sans-bold.woff", 700),
  ("droid-sans-italic.woff", 400, italic)
));
```

If there's only one variation, add **trailing comma** after first item to workaround a weird Sass bug:

```scss
@include font-faces('Bebas Neue', (
  ("bebas-neueu.woff", 400), // that last comma is crucial to prevent bug
));
```

## Font Sizes

```
font-sizes($sizes, $context)
```

Create responsive font size based on given parameters.

- `$sizes` (list) - Font sizes on various media query breakpoint
- `$context` (px) *(optional)* - Font size of this element's container. Leave empty if you didn't change that.

**EXAMPLE**

```scss
// Base size is 20px, below medium screen is 18px, and so on
.my-div {
  @include font-sizes(
    (base: 20px, medium: 18px, small: 16px, mini: 14px)
  );
}

// You can use px to define screen size instead of keyword
.my-div2 {
  @include font-sizes(
    (base: 22px, 1000px: 20px, 800px: 18px)
  );
}

// Second parameter is the EM context, the font size of the parent wrapper
.my-div3 {
  @include font-sizes(
    (base: 20px, small: 16px),
    24px
  );
}
```