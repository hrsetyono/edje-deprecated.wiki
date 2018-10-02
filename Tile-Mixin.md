
```
tile()
  $per_row       (int) Amount of blocks on each row
  $per_row_small (int) For small screen <=768px
  $per_row_mini  (int) For mini screen <=480px
  $gap           (px) Distance between block
  $collapse      (bool)
```

This mixin should only be applied on `<h-tile>` element.

**EXAMPLE**

```html
<h-tile class="product-tile">
  <div> ... </div>
  <div> ... </div>
</h-tile>
```

```sass
.product-tile {
  @include tile(6, 4, 2);
}
```