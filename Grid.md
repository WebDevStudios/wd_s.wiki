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