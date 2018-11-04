**TABLE OF CONTENTS**

- [Grid System](#grid-system)
- [Grid Mixin](#grid-mixin)
- [Tile System](#tile-system)
- [Tile Mixin](#tile-mixin)

# Grid System

    <h-row>
    <h-column>
    .large-x
    .small-x

Our Grid is divided into **12 columns**. Start with `<h-row>` followed by `<h-column>`.

```html
<h-row>
  <h-column class="large-8"> </h-column>
  <h-column class="large-4"> </h-column>
</h-row>
```

![Edje Grid - Large only](http://cdn.setyono.net/edge/grid-large.jpg)

```html
<h-row>
  <h-column class="large-8 small-6"> </h-column>
  <h-column class="large-4 small-6"> </h-column>
</h-row>
```

![Edje Grid - Large and Small](http://cdn.setyono.net/edge/grid-large-small.jpg)

**Note**:

- Large is above 768px by default.

- Small is below or equal to 768px.

Nesting
-----------

```html
<h-row>
  <h-column class="large-8">
    <h-row>
      <h-column class="large-2"> </h-column>
      <h-column class="large-10"> </h-column>
    </h-row>
  </h-column>
  <h-column class="large-4"> </h-column>
</h-row>
```

![Edje Grid - Nesting](http://cdn.setyono.net/edge/grid-nesting.jpg)

Collapse
-----------

    .collapse

Remove the gutter.

```html
<h-row class="collapse">
  <h-column class="large-9 small-6"> </h-column>
  <h-column class="large-3 small-6"> </h-column>
</h-row>
```

![Edje Grid - Collapse](http://cdn.setyono.net/edge/grid-collapse.jpg)

Centering
-----------

    .centered
    .small-centered

Horizontally centering a column. It is inherited on small screen.

```html
<h-row>
  <h-column class="large-7 small-7 centered"> </h-column>
</h-row>
```

![Edje Grid - Centered](http://cdn.setyono.net/edge/grid-centered.jpg)

Offset
-----------

    .offset-x
    .small-offset-x

Offset leaves a **gap** before a column.

It is ignored on small screen unless the small offset is specified.

```html
<h-row>
  <h-column class="large-2"> </h-column>
  <h-column class="large-6 offset-4"> </h-column>
</h-row>
```

![Edje Grid - Offset](http://cdn.setyono.net/edge/grid-offset.jpg)

-----

# Grid Mixin


    row()
      $gutter   (px) Distance between columns
      $rim      (px) Distance from edge of screen
      $width    (px) Grid's max width
      $collapse (bool)

    column()
      $size     (int) Large sizing
      $small    (int) Small sizing
      $mini     (int) Mini sizing
      $offset   (int) Large offset
      $centered (bool)
      $total    (int) Total number of columns

Custom grid makes the markup cleaner and easier to change.

```html
<h-row>
  <h-column class="sidebar"></h-column>
  <h-column class="content"></h-column>
</h-row>
```

```sass
.sidebar {
  @include column($size: 2, $small: 4, $mini: 12);
  // or
  @include column(2, 4, 12);
}

.main {
  @include column(10, 8, 12);
}
```

**Note**:

- Custom row and column MUST be applied to `h-row` and `h-column` elements respectively.

### Gutter

Custom gutter is applied to the row

```html
<h-row class="my-row">
  <h-column class="large-3"></h-column>
  <h-column class="large-9"></h-column>
</h-row>
```

```sass
.my-row {
  @include row($gutter: 50px);
}
```

### Responsive Gutter

Unlike the column's sizing. There's no parameter called `small-gutter` or `mini-gutter`.

So, the workaround is to use media query:

```sass
.my-row {
  @include row($gutter: 50px);

  @include below(small) {
    @include row($gutter: 20px);
  }
}
```

**Note**:

- Use the same workaround for column's `offset`.

### Collapse

Collapse is also applied to the row

```html
// HTML
<h-row class="my-row">
  ...
</h-row>
```

```sass
.my-row {
  @include row($collapse: true);
}
```

### Total Columns

You can either use `$total` parameter or fraction:

```sass
.content {
  @include column($size: 7, $offset: 3, $total: 15);
}

// or

.content {
  @include column($size: 7 / 15, $offset: 3 / 15);
}
```

-----

# Tile System

    <ul>
    <li>
    .tile-x
    .small-tile-x

Evenly divides a list into block size.

```html
<ul class="tile-3 small-tile-2">
  <li> 1 </li>
  <li> 2 </li>
  <li> 3 </li>
  <li> 4 </li>
  <li> 5 </li>
</ul>
```

![Edje Grid - Tile](http://cdn.setyono.net/edge/grid-tile.jpg)

Each tile will expand 100% on small screen when the small size is not specified.

Just like row, you can collapse it to remove the gutter:

```html
<ul class="tile-7 collapse"> ... </ul>
```

**Note**:

- The `ul` and `li` elements have magic in them. So try not to add your own CSS there.

-----

# Tile Mixin

```
tile($size, ...)

```

Create a row of blocks that can wrap to next line. The class for custom tile MUST contain the word "tile"

-   `$size` (int) - Blocks per row.
-   `$small` (int) *(optional)* - Blocks per row if below small screen. If left empty, become 100% width.
-   `$mini` (int) *(optional)* - Blocks per row if below mini screen. If left empty, follow small size.
-   `$gutter` (px) *(optional)* - Horizontal spacing per block. If left empty, uses default value.
-   `$collapse` (bool) *(optional)* - If set to true, no horizontal spacing.

EXAMPLE

```text-html-basic
<ul class="product-tile">
  <li> ... </li>
  <li> ... </li>
</ul>
```

```source-sass
.product-tile {
  @include tile(7, 4, 2);
}

// Or if you want to skip some parameters, use key-value pair

.product-tile {
  @include tile(7, $gutter: 30px);
}
```