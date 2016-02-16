    <ul>
    <li>
    .tile-x
    .small-tile-x

Evenly divides a list into block size.

    <ul class="tile-3 small-tile-2">
      <li> 1 </li>
      <li> 2 </li>
      <li> 3 </li>
      <li> 4 </li>
      <li> 5 </li>
    </ul>

![Edje Grid - Tile](http://cdn.setyono.net/edge/grid-tile.jpg)

Each tile will expand 100% on small screen when the small size is not specified.

Just like row, you can collapse it to remove the gutter:

    <ul class="tile-7 collapse"> ... </ul>

**Note**:

- The `ul` and `li` elements have magic in them. So try not to add your own CSS there.
