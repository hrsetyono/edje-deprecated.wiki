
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

    // HTML
    <h-row>
      <h-column class="sidebar"></h-column>
      <h-column class="content"></h-column>
    </h-row>


    // SCSS
    .sidebar {
      @include column($size: 2, $small: 4, $mini: 12);
      // or
      @include column(2, 4, 12);
    }

    .main {
      @include column(10, 8, 12);
    }

**Note**:

- Custom row and column MUST be applied to `h-row` and `h-column` elements respectively.

### Gutter

Custom gutter is applied to the row

    // HTML
    <h-row class="my-row">
      <h-column class="large-3"></h-column>
      <h-column class="large-9"></h-column>
    </h-row>


    // SCSS
    .my-row {
      @include row($gutter: 50px);
    }

### Responsive Gutter

Unlike the column's sizing. There's no parameter called `small-gutter` or `mini-gutter`.

So, the workaround is to use media query:

    .my-row {
      @include row($gutter: 50px);

      @include below(small) {
        @include row($gutter: 20px);
      }
    }

**Note**:

- Use the same workaround for column's `offset`.

### Collapse

Collapse is also applied to the row

    // HTML
    <h-row class="my-row">
      ...
    </h-row>


    // SCSS
    .my-row {
      @include row($collapse: true);
    }

### Total Columns

You can either use `$total` parameter or fraction:

    .content {
      @include column($size: 7, $offset: 3, $total: 15);
    }

    // or

    .content {
      @include column($size: 7 / 15, $offset: 3 / 15);
    }
