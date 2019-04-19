Outside of mixins, there are also a handy dandy set of functions we use in our Sass to make our lives easier.

## Line Height (lh)
Calculates a unitless line-height.
```
@param {int} $line-height - The desired line-height.
@param {int} $font-size [16px] - The font-size used to calculate the line-height.

@example scss
.element-one {
    font-size: rem(16);
    line-height: lh(22,16)
}

// CSS Output
.element-one {
    font-size: 1rem;
    line-height: 1.375;
}

@function lh($line-height, $font-size: $base-context) {

    @if not unitless($line-height) {
        $line-height: strip-units($line-height);
    }

    @if not unitless($font-size) {
        $font-size: strip-units($font-size);
    }

    @return $line-height / $font-size;
}

```

## Reverse List
Reverses a Sass map's order. For use with the z-index mixin.
```
@function reverse-list($list, $recursive: false) {
    $result: ();

    @for $i from length($list) * -1 through -1 {
        @if type-of(nth($list, abs($i))) == list and $recursive {
            $result: append($result, reverse-list(nth($list, abs($i)), $recursive));
        } @else {
            $result: append($result, nth($list, abs($i)));
        }
    }

    @return $result;
}
```

## Strip Units
Strips the unit from a number.
```
@param {Number (With Unit)} $value

@example scss - Usage
    $dimension: strip-units(10em);

@example css - CSS Output
    $dimension: 10;

@return {Number (Unitless)}

@function strip-units($value) {
    @return ($value / ($value * 0 + 1));
}
```