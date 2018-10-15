## Triangle

    triangle( $width, $direction, $color, $height )

Parameters:

- **$width** - The width of triangle .
- **$direction** (optional) - Either top (default), right, bottom, left, top-right, top-left, bottom-right, bottom-left.
- **$color** (optional) - Default to main color.
- **$height** (optional) - If not specified, triangle become equalateral.

Usually used inside **::before** or **::after** like seen below:

```sass
.my-div::before {
  @include triangle( 20px, top-right, #110892 ); 
  content: "";
  position: absolute;
  top: 0;
  right: 0;
}
```

## EM Converter

```sass
.post p {
  font-size: em(14px);  
}

// Result
.post p {
  font-size: 0.875em;
}
```

The default em size is 16px. It is defined in variable `$font-size`.

If the base size is not default, pass it as second parameter:

```html
<h1 class="title">
  Hello <em>World</em>
</h1>
```

```sass
.title {
  font-size: em(40px);

  em {
    font-size: em(45px, 40px);
  }
}
```

## Media Query

    below( $size )
    above( $size )
    between( $smaller-size, $larger-size )

The parameter `$size` can accept pixel or keyword. Available keywords are `large`, `medium`, `small`, and `mini`. They correspond to variables defined in setting.

```sass
p {
  color: black;

  @include below(medium) {
    color: blue;
  }

  @include below(960px) {
    color: red;
  }

  @include below(small) {
    color: yellow;
  }
}
```

**Note**

- *Below* means less than or equal to (`<=`).

- *Above* means more than (`>`).

- *Between* is inclusive to both (`>= smaller-size` and `<= larger-size`).


## Supports (>2.0)

```
supports( $browser );
```

Add styles that only run in specific browser. Possible parameters are: `ie`, `firefox`, and `webkit`.

```sass
p {
  color: black;

  @include supports(ie) {
    ...
  }
}
```

## Clearfix

Clear the floating of child elements. Apply this to parent element.

```sass
.wrapper {
  @include clearfix;
}
```

## CSS3 Prefixer

Added prefix to style that needs it. Available mixins are listed below:

**TRANSFORM**

- transform
- transform-origin
- perspective
- perspective-origin

```scss
// Example
.my-div {
  @include transform(translateX(10px) translateY(50%) );
  @include transform-origin(top center);
}
```

**ANIMATION**

```scss
animate()
  $name     - the animation name
  @content  - the keyframes


// Example
@include animate("fadeIn") {
  from {
    opacity: 0;
  }

  to {
    opacity: 1;
    @include transform(none);
  }
}
```

```html
<!-- Add the name as class, in conjunction with `.animated` -->
<div class="animate fadeIn"> ... </div>

<!-- In Edje template, add [data-animate] to start animating only when visible on scroll. -->
<div data-animate="fadeIn"> ... </div>

<!-- We can also add delay in milisecond -->
<div data-animate="fadeIn 200"> ... </div> <!-- start animating 200ms after being visible -->
<div data-animate="fadeIn 400"> ... </div>
<div data-animate="fadeIn 600"> ... </div>
```

**OTHER**

```scss
// PLACEHOLDER
.my-input {
  @include placeholder {
    color: red;
    font-weight: 700;
  }
}

// DISPLAY-FLEX
.my-flex {
  @include display-flex;
  flex-direction: column;
  justify-content: center;
}

// DISPLAY-GRID
.my-grid {
  @include display-grid;
  grid-template-columns: repeat(12, 1fr);
}
```