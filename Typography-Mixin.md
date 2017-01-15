## Font Face

```
font-face()
  $name        str
  $files  list
```

Create multiple @font-face declaration.

```scss
@include font-face('Droid Sans', (
  ("droid-sans.woff", 400, normal),
  ("droid-sans-bold.woff", 700, normal),
  ("droid-sans-italic.woff", 400, italic)
));
```

## Font Sizes

```
font-sizes()
  $sizes    list
  $context  px
```

Create responsive font size based on given parameters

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