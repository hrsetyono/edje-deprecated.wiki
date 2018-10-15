## Triangle

Create a triangle shape by manipulating border.

    triangle( $width, $direction, $color, $height )

- **$width** - The width of triangle .
- **$direction** (optional) - Either `top` (default), `right`, `bottom`, `left`, `top-right`, `top-left`, `bottom-right`, `bottom-left`.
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

Convert pixel to EM unit. EM is a value relative to its container's font size.

```
em( $size, $base );
```

- **$size** - Number in pixel.
- **$base** (optional) - The container's font size. Default to Body's font size which is 16px.

```sass
.post p {
  font-size: em(14px); // resulting to 0.875em
}
```

Below is an example when the context is different. Let's say `h1` font size is 40 px and you want to make bolded text inside it larger:

```html
<h1 class="title">
  Hello <strong> World </strong>
</h1>
```

```sass
.title strong {
  font-size: em(48px, 40px); // resulting to 1.2em
}
```

## Media Query

Add block that responds to specific screen size

    below( $size ) { }
    above( $size ) { }
    between( $smaller-size, $larger-size ) { }

- **$size** - Can be `large`, `medium`, `small`, `mini`, or number in pixel. The sizing for those keywords are defined in setting.

```sass
p {
  @include above(1000px) {
    color: blue;
  }

  @include between(small, medium) {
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

Add block that responds in specific browser.

```
supports( $name ) { }
```

- **$name** - Browser name. Available keywords are `ie`, `firefox`, and `webkit`. We are currently working on how to differentiate Chrome and Safari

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

**ANIMATE**

Create an animation class and its keyframes.

```
animate( $name ) { }
```

- **$name** - Name of the animation. We recommend camelcase without space like "fadeInUp". 

```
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

After that, there are 2 ways to apply the animation:

1. Use it in class together with "animate". It will start animating as soon as the page loads.

    ```html
    <div class="animate fadeIn"> ... </div>
    ```

2. Use it in attribute [data-animate]. It will start animating when visible on scroll.

    ```html
    <div data-animate="fadeIn"> ... </div>

    <!-- Add delay in millisecond -->
    <div data-animate="fadeIn 200"> ... </div>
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