
    grid()
      $columns  (int) Total number of columns per row
      $gap      (px)  Distance between columns
      $rim      (px)  Distance from edge of screen
      $width    (px)  Grid's max width
      $collapse (bool)

    column()
      $size       (int) Column size for large screen >768px
      $size_small (int) For small screen <=768px
      $size_mini  (int) For mini screen <=480px
      
Custom grid makes the markup cleaner and easier to change.

```html
<h-grid class="my-grid">
  <div class="sidebar"></div>
  <div class="content"></div>
</h-grid>
```

```sass
.my-grid {
  @include grid( $columns:10, $gap: 40px );
}

.sidebar {
  @include column(3, 4, 10); // 3 on large, 4 on small, 10 on mini screen
}

.main {
  @include column(7, 6, 10);
}
```

### Responsive Gap

There's no parameter for gap in small screen, so use media query block instead.

```sass
.my-grid {
  @include grid( $gap: 40px );

  @include below(small) {
    @include grid( $gap: 10px );
  }
}
```