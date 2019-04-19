With the removal of Bourbon and Neat from wd_s, we ported over some of the more often used mixins and created some additional ones to boot.

## Color Classes (colors)
Quickly and easily create color presentational classes. Includes background-color, color, and fill classes.
```
@param {map} $colors [$theme-colors] - The theme color map.

@example scss - Basic usage.
@include colors($theme-colors);

@example css - Output
.background-blue {
    background-color: #00f;
}
.color-blue {
    color: #00f;
}
.fill-blue {
    fill: #00f;
}
```

## Directional Property (_directional-property)
Builds directional properties by parsing CSS shorthand values. For example, a value of `10px null` will output top and bottom directional properties, but the `null` skips left and right from being output.
```
@argument {string} $property
Base property.

@argument {string} $suffix
Suffix to append. Use `null` to omit.

@argument {list} $values
List of values to set for the property.

@example scss
.element {
    @include _directional-property(border, width, null 5px);
}

// CSS Output
.element {
    border-right-width: 5px;
    border-left-width: 5px;
}

@require {function} _compact-shorthand

@require {function} _contains-falsy

@access private
```

## Grid Mixins

### Full Width (full-width)
Creates a full-width block.
```
@mixin full-width {
    max-width: 100%;
    width: 100%;
}
```

### Half (half)
Creates a 50% block.
```
@mixin half {

    @include media($tablet-landscape) {
        flex-basis: calc(50% - #{rem(25)});
        flex-grow: 0;
        flex-shrink: 0;
        width: calc(50% - #{rem(25)}); // For IE11.
    }

    &:nth-child(odd) {
        @include margin(0 0 rem(25) 0);

        @include media($tablet-landscape) {
            @include margin(0 rem(50) 0 0);
        }
    } // &:first-child
}
```

### Third (third)
Creates a one-third block.
```
@mixin third {
    @include margin(0 0 rem(25) 0);

    @include media($tablet-landscape) {
        @include margin(0 rem(50) rem(50) 0);

        flex: 0 0 calc(33.33% - #{rem(33.33)});
        width: calc(33.33% - #{rem(33.33)}); // For IE11.
    }

    &:nth-child(3n + 3) {
        @include margin(0 0 rem(50));

        @include media($tablet-landscape) {
            @include margin(0 0 rem(50));
        }
    } // &:first-child
}
```

### Quarter (quarter)
Creates a one-quarter block.
```
@mixin quarter {
    @include margin(0 0 rem(25) 0);

    @include media($tablet-landscape) {
        @include margin(0 rem(50) rem(50) 0);

        flex: 0 0 calc(25% - #{rem(37.5)});
        width: calc(25% - #{rem(37.5)}); // For IE11.
    }

    &:nth-child(4n + 4) {
        @include margin(0 0 rem(50));

        @include media($tablet-landscape) {
            @include margin(0 0 rem(50));
        }
    } // &:first-child
}
```

### Sidebar Right (left-two-thirds, right-third)
Creates a layout with the sidebar on the right side of the screen.
```
@mixin left-two-thirds {

    @include media($tablet-landscape) {
        flex-basis: calc(66.66% - #{$gutter * 3});
        flex-grow: 0;
        flex-shrink: 0;
        width: calc(66.66% - #{$gutter * 3}); // For IE11.
    }
}

@mixin right-third {

    @include media($tablet-landscape) {
        flex-basis: 33%;
        flex-grow: 0;
        flex-shrink: 0;
        margin-left: auto;
        margin-right: 0;
        width: 33%; // For IE11.
    }
}
```

### Sidebar Left
Creates a layout with the sidebar on the left side of the screen.
```
@mixin left-third {

    @include media($tablet-landscape) {
        flex-basis: 33%;
        flex-grow: 0;
        flex-shrink: 0;
        margin-left: 0;
        width: 33%; // For IE11.
    }
}

@mixin right-two-thirds {

    @include media($tablet-landscape) {
        flex-basis: calc(66.66% - #{$gutter * 3});
        flex-grow: 0;
        flex-shrink: 0;
        margin-left: auto;
        width: calc(66.66% - #{$gutter * 3}); // For IE11.
    }
}
```

## List Reset (list-reset)
Reset all padding and styles on both unordered and ordered lists.
```
@example scss - Basic Usage Sass
.foo-list {
    @include list-reset;
}

@example scss - Basic Usage CSS Output
.foo-list {
    clear: both;
    content: "";
    display: table;
    margin: 0;
    padding: 0;
    list-style: none;
}
```

## Margin (margin)
Provides a concise, one-line method for setting `margin` on specific edges of a box. Use a `null` value to “skip” edges of the box with standard CSS shorthand.
```
@argument {list} $values
List of margin values; accepts CSS shorthand.

@example scss
.element {
    @include margin(null auto);
}

// CSS Output
.element {
    margin-left: auto;
    margin-right: auto;
}

@example scss
.element {
    @include margin(10px 3em 20vh null);
}

// CSS Output
.element {
    margin-bottom: 20vh;
    margin-right: 3em;
    margin-top: 10px;
}

@require {mixin} _directional-property
```

## Media Query (media)
Easy mixin for media queries.
```
@param {string} $min min width for breakpoint. Can be null.
@param {string} $max max width if applicable. Default null.
@param {string} $media default 'screen'.
@param {string} $orientation. default null. portrait, landscape, etc.

@example scss - Usage.
.test {
    @include media($tablet-portrait) {
    }
}

@example css - Output
@media screen and (min-width: 600px) {
    .test {}
}
@example scss - Usage 2.
@mixin media(null, $tablet-portrait) {
    .test {}
}

@example css - Output 2
@media screen and (max-width: 600px) {
    .test {}
}
@example scss - Usage 3.
@mixin media($desktop, $tablet-portrait, all, portrait) {
    .test {}
}

@example css - Output 3
@media all and (min-width: 1200px) and (max-width: 600px) and (orientation: portrait) {
    .test {}
}
```

## Padding (padding)
Provides a concise method for targeting `padding` on specific sides of a box. Use a `null` value to “skip” a side.
```
@argument {list} $values
List of padding values; accepts CSS shorthand.

@example scss
.element-one {
    @include padding(null 1rem);
}

// CSS Output
.element-one {
    padding-left: 1rem;
    padding-right: 1rem;
}

@example scss
.element-two {
    @include padding(10vh null 10px 5%);
}

// CSS Output
.element-two {
    padding-bottom: 10px;
    padding-left: 5%;
    padding-top: 10vh;
}

@require {mixin} _directional-property
```

## Position (position)
Provides a concise, one-line method for setting an element’s positioning properties: `position`, `top`, `right`, `bottom` and `left`. Use a `null` value to “skip” an edge of the box.
```
@argument {string} $position
A CSS position value.

@argument {list} $box-edge-values
List of lengths; accepts CSS shorthand.

@example scss
.element {
    @include position(relative, 0 null null 10em);
}

// CSS Output
.element {
    left: 10em;
    position: relative;
    top: 0;
}

@example scss
.element {
    @include position(absolute, 0);
}

// CSS Output
.element {
    position: absolute;
    top: 0;
    right: 0;
    bottom: 0;
    left: 0;
}

@require {function} _is-length

@require {function} _unpack-shorthand
```

## Pixel To EM (em)
Convert pixels to ems eg. for a relational value of 12px write `em(12)` when the parent is `16px`. If the parent is another value, say `24px`, write `em(12, 24)`.
```
@example scss
.element-one {
    font-size: em(16);
}

// CSS Output
.element-one {
    font-size: 1em;
}

@example scss
.element-two {
    font-size: em(32, 14);
}

// CSS Output
.element-two {
    font-size: 2.286em;
}
```

## Pixel To REM (rem)
Convert pixels to rems eg. for a relational value of 12px write rem(12). Assumes `$em-base` is the font-size of `<html>`.
```
@example scss
.element-one {
    font-size: rem(16);
}

// CSS Output
.element-one {
    font-size: 1rem;
}

@example scss
.element-two {
    font-size: rem(32, 14);
}

// CSS Output
.element-two {
    font-size: 2.286rem;
}
```

## Size (size)
Sets the `width` and `height` of the element in one statement.
```
@argument {number (with unit) | string} $width

@argument {number (with unit) | string} $height [$width]

@example scss
.first-element {
    @include size(2em);
}

// CSS Output
.first-element {
    width: 2em;
    height: 2em;
}

@example scss
.second-element {
    @include size(auto, 10em);
}

// CSS Output
.second-element {
    width: auto;
    height: 10em;
}

@require {function} _is-size
```

## Sprites (sprite, sprite-width, sprite-height, sprite-position, sprite-image, sprites)
SCSS variables are information about icon's compiled state, stored under its original file name

```
.icon-home {
  width: $icon-home-width;
}
```

The large array-like variables contain all information about a single icon `$icon-home`: x y offset_x offset_y width height total_width total_height image_path

At the bottom of this section, we provide information about the spritesheet itself `$spritesheet`:
width height image `$spritesheet-sprites`
```
$spritesheet-width: 0;
$spritesheet-height: 0;
$spritesheet-image: 'assets/images/sprites.png';
$spritesheet-sprites: ();
$spritesheet: (0, 0, 'assets/images/sprites.png', $spritesheet-sprites, );
```

The provided mixins are intended to be used with the array-like variables
```
.icon-home {
    @include sprite-width($icon-home);
}

.icon-email {
    @include sprite($icon-email);
}

@mixin sprite-width($sprite) {
    width: nth($sprite, 5);
}

@mixin sprite-height($sprite) {
    height: nth($sprite, 6);
}

@mixin sprite-position($sprite) {
    $sprite-offset-x: nth($sprite, 3);
    $sprite-offset-y: nth($sprite, 4);
    background-position: $sprite-offset-x  $sprite-offset-y;
}

@mixin sprite-image($sprite) {
    $sprite-image: nth($sprite, 9);
    background-image: url('#{$sprite-image}');
}

@mixin sprite($sprite) {
    @include sprite-image($sprite);
    @include sprite-position($sprite);
    @include sprite-width($sprite);
    @include sprite-height($sprite);
}
```

The `sprites` mixin generates identical output to the CSS template but can be overridden inside of SCSS `@include sprites($spritesheet-sprites)`
```
@mixin sprites($sprites) {
    @each $sprite in $sprites {
        $sprite-name: nth($sprite, 10);

        .#{$sprite-name} {
            @include sprite($sprite);
        }
    }
}
```