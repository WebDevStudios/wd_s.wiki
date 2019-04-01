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