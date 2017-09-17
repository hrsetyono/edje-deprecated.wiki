
    tile($size, ...)

Create a row of blocks that can wrap to next line. The **class** for custom tile MUST contain the word "tile"

- `$size` (int) - Blocks per row.
- `$small` (int) *(optional)* - Blocks per row if below small screen. If left empty, become 100% width.
- `$mini` (int) *(optional)* - Blocks per row if below mini screen. If left empty, follow small size.
- `$gutter` (px) *(optional)* - Horizontal spacing per block. If left empty, uses default value.
- `$collapse` (bool) *(optional)* - If set to true, no horizontal spacing.

**EXAMPLE**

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

// Or if you want to skip some parameters, use key-value pair

.product-tile {
  @include tile(7, $gutter: 30px);
}
```