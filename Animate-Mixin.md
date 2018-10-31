Create an animation class and its keyframes.

```
animate( $name ) { @content }
```

- **$name** - Name of the animation. We recommend camelcase without space like "fadeInUp". 
- **@content** - The keyframe animation.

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

2. Use it in attribute [data-animate] and add [this extra JS](https://gist.github.com/hrsetyono/9e24e635dbbe337a691a397baba710fe). It will start animating when visible on scroll.

    ```html
    <div data-animate="fadeIn"> ... </div>

    <!-- Add delay in millisecond -->
    <div data-animate="fadeIn 200"> ... </div>
    <div data-animate="fadeIn 400"> ... </div>
    <div data-animate="fadeIn 600"> ... </div>
    ```