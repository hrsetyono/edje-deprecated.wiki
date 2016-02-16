
    tile()
      $size      (int)
      $small     (int)
      $mini      (int)
      $gutter    (px)
      $collapse  (bool)

The **class** for custom tile MUST contain the word "tile"

```html
<ul class="product-tile">
  <li> ... </li>
  <li> ... </li>
</ul>
```

```sass
.product-tile {
  @include tile(7, 4, 2);
}
```