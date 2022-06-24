Not a hook or a filter? Not a template tag used to output something directly in a template or template part? Then you've come to the right place! Our `/inc/extras.php` file provides functions that act independently of the theme templates.

## Is Blog Categorized?

`get_categorized_blog`

Returns true if a blog has more than 1 category.

**Usage:**

```php
if ( get_categorized_blog() ) {
	// There are several categories
} else {
	// There is only one category
}
```

**Output:** There is no output; this template tag returns `true` or `false` depending on the number of categories present on a site.

**Location:** `/inc/functions/get-categorized-blog.php`

## Get Attachment ID

`get_attachment_id_from_url`

Get an attachment ID from its URL.

**Usage:** `<?php echo get_attachment_id_from_url( 'http://wdunderscores.dev/wp-content/uploads/2013/03/man-of-steel.jpg' ); ?>`

**Output:** `1040`

**Location:** `/inc/functions/get-attachment-id-from-url.php`

## Copyright Year Shortcode

`create_shortcode_copyright_year`

Creates a Shortcode to display copyright year.

**Usage:**

```php
[wds_copyright_year]
[wds_copyright_year starting_year="2010" separator=" – "]
[wds_copyright_year starting_year="2015" separator=" / "]
```

**Output:**

```php
2018
2010 – 2018
2015 / 2018
```

**Location:** `/inc/shortcodes/create-shortcode-copyright-year.php`

## Get SVG

`get_svg`

Outputted by the `print_svg` function (inside `inc/template-tags`) and accepts the same args as above.

**Usage:**

```php
get_svg( array(
		'icon'         => 'facebook-square',
		'title'        => __( 'Facebook square icon', '_s' ),
		'desc'         => __( 'A rounded square version of the Facebook logo', '_s' ),
		'color'        => '#ffff00',
		'stroke-width' => '0.5',
		'height'       => '48',
		'width'        => '48',
	)
);
```

**Output**
`Stringified svg`

```html
<svg
  height="48"
  width="48"
  color="#ffff00"
  stroke-width="0.5"
  class="icon facebook-square"
  aria-labelledby="title-facebook-square-icon-67297 desc-facebook-square-icon-67297"
  role="img"
>
  <title id="title-facebook-square-icon-67297">Facebook square icon</title>
  <desc id="desc-facebook-square-icon-67297">
    A rounded square version of the Facebook logo
  </desc>
  <use xlink:href="#facebook-square"></use>
</svg>
```

**Location:** `/inc/functions/get-svg.php`
