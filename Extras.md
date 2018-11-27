Not a hook or a filter? Not a template tag used to output something directly in a template or template part? Then you've come to the right place! Our `/inc/extras.php` file provides functions that act independently of the theme templates.

## Is Blog Categorized?
`_s_categorized_blog`

Returns true if a blog has more than 1 category.

**Usage:**
``` php
if ( _s_categorized_blog() ) {
	// There are several categories
} else {
	// There is only one category
}
```

**Output:** There is no output; this template tag returns `true` or `false` depending on the number of categories present on a site.

**Location:** /inc/extras.php

## Get Attachment ID
`_s_get_attachment_id_from_url`

Get an attachment ID from its URL.

**Usage:** `<?php echo _s_get_attachment_id_from_url( 'http://wdunderscores.dev/wp-content/uploads/2013/03/man-of-steel.jpg' ); ?>`

**Output:** `1040`

**Location:** /inc/extras.php

## Get Placeholder Image From Unsplash
`_s_get_placeholder_unsplash`

Returns a photo from [Unsplash.com](Unsplash.com) wrapped in an `<img>` that can be used in a theme.

**Usage:**
``` php
<?php
$args = array(
    'width'    => 400,
    'height'   => 400,
    'category' => 'food',
    'keywords' => 'pizza',
);
echo _s_get_placeholder_unsplash( $args );
?>
```

**Output:** `<img src="https://source.unsplash.com/category/food/200x400?pizza" width="200" height="400" alt="WebDevStudios Placeholder Image">`

**Location:** /inc/extras.php

## Copyright Year Shortcode
`_s_copyright_year`

Shortcode to display copyright year.

**Usage:**
``` php
[_s_copyright_year]
[_s_copyright_year starting_year="2010" separator=" – "]
[_s_copyright_year starting_year="2015" separator=" / "]
```

**Output:**
``` php
2018
2010 – 2018
2015 / 2018
```

**Location:** /inc/extras.php