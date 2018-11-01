**This feature is available since v3.0**

Recently there's this trend of writing CSS by using many single-purpose class. For example, this is how most of us write CSS:

```html
<div class="my-container">
</div>
```

```css
.my-container {
  background-color: blue;
  border: 2px solid red;
  color: white;
  font-size: 18px;
}
```

In Functional CSS, we break down those styling into each individual class:

```html
<div class="bg-blue b-2 b-red c-white f-18">
</div>
```

```css
.bg-blue { background-color: blue; }
.b-2 { border: 2px solid black; }
.b-red { border-color: red; }
.c-white { color: white; }
.f-18 { font-size: 18px; }
```

Yep that look weird at first. But there are many benefits by doing that such as:

1. Easier for your team to be in the same page. By just reading the class, they can roughly know how it is styled.
1. Safer to change an element's styling on the fly. You don't need to be afraid of breaking `.my-container` in other pages.
1. [Read more here](https://www.mikecr.it/ramblings/functional-css/)

We believe this is a cleaner and more maintainable way of writing CSS.

**If you are interested, take a look at all the [available classes here](Functional-CSS---Available-Classes).**