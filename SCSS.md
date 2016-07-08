index.html
```
<link rel="stylesheet" type="text/css" href="main.css">

<div class="orange">orange</div>
<div class="purple">purple</div>
<div class="teal">teal</div>
```

main.scss
```
$list: (orange, purple, teal);

//Add your each-loop here
@each $item in $list {
  .#{$item} {
    background: $item;
  }
}
```

main.css
```
.orange {
  background: orange;
}

.purple {
  background: purple;
}

.teal {
  background: teal;
}

```
