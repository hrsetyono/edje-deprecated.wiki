```
.hide-for-<size>
.show-for-<size>

<size> = large / small / mini
```

Hide means hidden only on that size. Show means visible only on that size.

By default, the sizing measurements are:

- Large - above 767px
- Small - below or equal to 767px
- Mini - below or equal to 480px

**VISIBILITY SCALE**

```
0-----480-----767------------->
|-mini-|
|----small-----|
               |----large----->
```

**VISIBILITY TABLE**

✓ = visible

```
                   Large  Small  Mini

.hide-for-large      -      ✓     ✓
.hide-for-small      ✓      -     -
.hide-for-mini       ✓      ✓     -

.show-for-large      ✓      -     -
.show-for-small      -      ✓     ✓
.show-for-mini       -      -     ✓
```

From the table, we can see that some classes like .hide-for-large and .show-for-small have same result. It is up to your preference on which word makes more sense.