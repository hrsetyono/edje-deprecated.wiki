**TABLE OF CONTENTS**

- [Grid System](#grid-system)
- [Grid Mixin](#grid-mixin)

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