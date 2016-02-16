
    tile()
      $size      (int)
      $small     (int)
      $mini      (int)
      $gutter    (px)
      $collapse  (bool)

The **class** for custom tile MUST contain the word "tile"

    <ul class="product-tile">
      <li> ... </li>
      <li> ... </li>
    </ul>

    .product-tile {
      @include tile(7, 4, 2);
    }
