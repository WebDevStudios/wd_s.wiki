## Basics
The structure of grid uses `.container`, `.row` and `.col` as its base. The grid defaults to the full width of its container and is 12 columns wide.

- `container` In order to contain the grid, use the `.container` class. This is the outermost element for a module or block. 
- `row` This will create a horizontal block to contain vertical columns. This is the inner container for a module or block, and generally establishes the inner content width.
- `col` creates individual columns. You can use presentational classes such as `.col-6` to specify the width of each column.

### Example
```html
<div class="container">
  <div class="row">
    <div class="col col-6">6 columns no matter what viewport</div>
    <div class="col col-6">6 columns no matter what viewport</div>
  </div>
</div>
```
## Responsive Grid
You can also create columns that respond to different viewports. Code for small screens first, and let your layouts progressively enhance as they expand in width. Use a column number to specify the width.

- `col-s-*` Mobile viewports.
- `col-m-*` Tablet viewports.
- `col-l-*` Desktop viewports.

The example below will automatically create a fully-stacked mobile view, half-stacked tablet view, and a 4-column layout on desktop.

### Example
```html
<div class="container">
  <div class="row">
    <div class="col col-s-12 col-m-6 col-l-3">Column 1</div>
    <div class="col col-s-12 col-m-6 col-l-3">Column 2</div>
    <div class="col col-s-12 col-m-6 col-l-3">Column 3</div>
    <div class="col col-s-12 col-m-6 col-l-3">Column 4</div>
  </div>
</div>
```

## Going Full Width
Sometimes, it's nice to be able to break out of the container and display an image or video the full width of the viewport.

- `full-width` Break out of the container.

### Example
```html
<div class="container">
  <div class="row">
    <div class="full-width">This will "break out" of the container, and be the full width of the viewport!</div>
  </div>
</div>
```