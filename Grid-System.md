    <h-grid>
    .large-x
    .small-x

Our Grid is divided into **12 columns**. Start with `<h-grid>` followed by any elements with the class of `large-x`. X refers to the column size.

```html
<h-grid>
  <div class="large-8"> </div>
  <div class="large-4"> </div>
</h-grid>
```

![Edje Grid - Large only](http://cdn.setyono.net/edge/grid-large.jpg)

```html
<h-grid>
  <div class="large-8 small-6"> </div>
  <div class="large-4 small-6"> </div>
</h-grid>
```

![Edje Grid - Large and Small](http://cdn.setyono.net/edge/grid-large-small.jpg)

**Note**:

- Large is above 768px.

- Small is below or equal to 768px.

Nesting
-----------

```html
<h-grid>
  <div class="large-8">
    <h-grid>
      <div class="large-2"> </div>
      <div class="large-10"> </div>
    </h-grid>
  </div>
  <div class="large-4"> </div>
</h-grid>
```

![Edje Grid - Nesting](http://cdn.setyono.net/edge/grid-nesting.jpg)

Collapse
-----------

    .collapse

Remove the gutter.

```html
<h-grid class="collapse">
  <div class="large-9 small-6"> </div>
  <div class="large-3 small-6"> </div>
</h-grid>
```

![Edje Grid - Collapse](http://cdn.setyono.net/edge/grid-collapse.jpg)

Centering
-----------

Due to the constraint of CSS3 Grid, the only way to achieve centering is by adding empty column beforehand.

For example you want to center a 8-column. To make it look centered, add an empty 2-column before it.

```html
<h-grid>
  <div class="large-2> <div>
  <div class="large-8"> </div>
</h-row>
```

Offset
-----------

    .offset-x
    .small-offset-x

Offset leaves a **gap** before a column.

It is ignored on small screen unless the small offset is specified.

```html
<h-grid>
  <div class="large-2"> </div>
  <div class="large-6 offset-4"> </div>
</h-grid>
```

![Edje Grid - Offset](http://cdn.setyono.net/edge/grid-offset.jpg)
