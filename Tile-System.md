    <h-tile>
    .tile-x
    .small-tile-x

Divides blocks into evenly sized portion. Starts with `h-tile` and all of its children will be a tile.

```html
<h-tile class="tile-3 small-tile-2">
  <div> 1 </div>
  <div> 2 </div>
  <div> 3 </div>
  <div> 4 </div>
  <div> 5 </div>
</h-tile>
```

![Edje Grid - Tile](http://cdn.setyono.net/edge/grid-tile.jpg)

Just like row, you can collapse it to remove the gutter:

```html
<h-tile class="tile-7 collapse"> ... </h-tile>
```