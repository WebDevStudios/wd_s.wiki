## Basics
The structure of grid uses `.grid-container`, `.grid-x` and `.cell` as its base. The grid defaults to the full width of its container and is 12 columns wide. We use [Neat v1](http://neat.bourbon.io/docs/1.9.0/) to power our grid.

- `grid-container` In order to contain the grid, use the `.grid-container` class. This is the outermost element for a module or block. 
- `grid-x` This will create a horizontal block to contain vertical columns. This is the inner container for a module or block, and generally establishes the inner content width.
- `cell` creates individual columns which you can customize using Neat's on-demand grid mixin: [@include span-columns](http://neat.bourbon.io/docs/1.9.0/#span-columns).

### Example
```html
<div class="grid-container">
  <div class="grid-x">
    <div class="cell"></div>
  </div>
</div>
```

## Creating on-demand grid columns with Neat v1

This example will display three cards per row. View this example on [CodePen](https://codepen.io/webdevstudios/pen/OxMxVE). 

### Example HTML
```html
<div class="grid-container content-block">
  <div class="grid-x">
    <div class="cell">Column 1</div>
    <div class="cell">Column 2</div>
    <div class="cell">Column 3</div>
    <div class="cell">Column 4</div>
    <div class="cell">Column 5</div>
    <div class="cell">Column 6</div>
  </div>
</div>
```

### Example SASS
```sass
.grid-container {
  margin: 0 auto;
  max-width: 1140px;
}

.grid-x {
  @include outer-container;
}

.cell {

  @include media(min-width 640px) {
    @include span-columns(6 of 12);
    @include omega(2n);
  }
	
  @include media(min-width 960px) {
    @include omega-reset(2n);
    @include span-columns(4 of 12);
    @include omega(3n);	
  }	
}
```

