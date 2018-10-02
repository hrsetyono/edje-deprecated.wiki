> NOTES: This is documentation for old Grid System. For latest one, [visit here](Grid-System)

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
