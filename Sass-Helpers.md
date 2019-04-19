Helper classes are great! They take the monotony out of writing the same styles over and over again by applying those styles to a class that we can reuse instead.

## Spacing
Adds helper classes for easy padding and margin.

In the `/assets/sass/utilities/variables/_grid-var.scss` file, there is set a `$spacing-options` list. This can be modified to add additional values for use in the helper functions below.

The functions below do not need to be modified. They will automatically generate the necessary classes based on `$spacing-options`. If you ever need to add more values for additional helper classes, you need only to edit the `$spacing-options` file to do so.

### Padding
Adds padding helper classes based on the `$spacing-options` list.
```
@for $i from 1 through length($spacing-options) {
    $number: nth($spacing-options, $i);

    .pad-#{$number} {
        @include padding(rem($number));

        @if $number > 75 {
            @include media(null, $tablet-portrait) {
                @include padding(rem($number / 2));
            }
        }
    } // .pad-#{$option}

    .pad-#{$number}-0 {
        @include padding(rem($number) null);

        @if $number > 75 {
            @include media(null, $tablet-portrait) {
                @include padding(rem($number / 2) null);
            }
        }
    } // .pad-#{$option}-0

    .pad-top-#{$number} {
        padding-top: rem($number);

        @if $number > 75 {
            @include media(null, $tablet-portrait) {
                padding-top: rem($number / 2);
            }
        }
    } // .pad-top-#{$option}

    .pad-bottom-#{$number} {
        padding-bottom: rem($number);

        @if $number > 75 {
            @include media(null, $tablet-portrait) {
                padding-bottom: rem($number / 2);
            }
        }
    } // .pad-bottom-#{$option}

    .pad-0-#{$number} {
        @include padding(null rem($number));

        @if $number > 75 {
            @include media(null, $tablet-portrait) {
                @include padding(null rem($number / 2));
            }
        }
    } // .pad-0-#{$option}
} // end @for
```

### Margin
Adds margin helper classes based on the `$spacing-options` list.
```
@for $i from 1 through length($spacing-options) {
    $number: nth($spacing-options, $i);

    .margin-#{$number} {
        @include margin(rem($number));

        @if $number > 75 {
            @include media(null, $tablet-portrait) {
                @include margin(rem($number / 2));
            }
        }
    } // .margin-#{$option}

    .margin-#{$number}-0 {
        @include margin(rem($number) null);

        @if $number > 75 {
            @include media(null, $tablet-portrait) {
                @include margin(rem($number / 2) null);
            }
        }
    } // .margin-#{$option}-0

    .margin-top-#{$number} {
        margin-top: rem($number);

        @if $number > 75 {
            @include media(null, $tablet-portrait) {
                margin-top: rem($number / 2);
            }
        }
    } // .margin-top-#{$option}

    .margin-bottom-#{$number} {
        margin-bottom: rem($number);

        @if $number > 75 {
            @include media(null, $tablet-portrait) {
                margin-bottom: rem($number / 2);
            }
        }
    } // .margin-bottom-#{$option}

    .margin-0-#{$number} {
        @include margin(null rem($number));

        @if $number > 75 {
            @include media(null, $tablet-portrait) {
                @include margin(null rem($number / 2));
            }
        }
    } // .margin-0-#{$option}
} // end @for
```