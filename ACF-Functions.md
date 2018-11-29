# ACF Functions

## Display Content Blocks
`_s_display_content_blocks()`

Displays the [flexible content](https://www.advancedcustomfields.com/resources/flexible-content/) blocks. Called, currently, within the [template-acf.php](https://github.com/WebDevStudios/wd_s/blob/master/template-acf.php#L21) template.

**Usage:**
``` php
_s_display_content_blocks();
```

**Output:** Visual output can be seen in [ACF Content Blocks Documentation](https://github.com/WebDevStudios/wd_s/wiki/ACF-Content-Blocks#other-options).

## Display Block Options
`_s_display_block_options`

Gets block options for the flexible content output above. Handles wrapping div, classname, css attributes, and custom id and animation.

**Usage:**
``` php
// Start a <container> with possible block options.
_s_display_block_options(
	array(
		'container' => 'section', // Any HTML5 container: section, div, etc...
		'class'     => 'content-block', // Container class.
	)
);
```

**Output:**
``` html
<section class="content-block">
    /** Flexible Content Block Markup Here **/
</section>
```

Visual output can be seen in [ACF Content Blocks Documentation](https://github.com/WebDevStudios/wd_s/wiki/ACF-Content-Blocks#other-options).

## Get Animation Class
`_s_get_animation_class`

Gets animation class from `other options` within flexible content.

**Usage:** `_s_get_animation_class()`

**Output:**
Visual output can be seen in [ACF Content Blocks Documentation](https://github.com/WebDevStudios/wd_s/wiki/ACF-Content-Blocks#other-options).

## Block Expiration Check
`_s_has_block_expired`

Adds ability to show/hide function based on start/end date field data.

**Usage:**
``` php
_s_has_block_expired(
    array(
        'start_date' => $other_options['start_date'],
        'end_date'   => $other_options['end_date'],
    )
) 
```

Where the start and end date are timestamps. Element or flexible content fields are displayed if today's date doesn't fall after the `start_date` or before the `end_date` or if those fields are empty.

## Get Content Layout Title
`_s_acf_flexible_content_layout_title`

Update Layout Titles with Subfield Image and Text Fields. This filter adds the block's image/thumbnail to the flexible content field, a color block if a background color is selected, a video icon if a video is selected, else returns the block title.

![screenshot 2018-03-23 10 28 46](https://user-images.githubusercontent.com/5230729/37841311-0dbc88a6-2e85-11e8-91ba-e96d303523dd.jpg)

See [ACF Documentation](http://www.advancedcustomfields.com/resources/acf-fields-flexible_content-layout_title/) for additional options and for how this filter works.

## Get Flexible Type
`s_return_flexible_content_layout_value`

Return flexible content field value by type.

**Usage:**
`_s_return_flexible_content_layout_value( $background_type );`

**Output**
`string` Output would be a background type, aka color, video, image, or none.

## Adds CSS To Head
`_s_flexible_content_layout_title_acf_admin_head`

Set Admin Styles for Flexible Content Layout Image/Title in `_s_acf_flexible_content_layout_title()`.

**Usage**
`add_action( 'acf/input/admin_head', '_s_flexible_content_layout_title_acf_admin_head' );`

See [ACF Documentation](https://www.advancedcustomfields.com/resources/acf_load_field/) for additional info.

## Add Color Thumbnails to Color Picker
`_s_acf_load_color_picker_field_choices`

Load colors dynamically into select field from _s_get_theme_colors().

See [ACF Documentation](https://www.advancedcustomfields.com/resources/acf-input-admin_head/) for additional info.

![screenshot 2018-10-05](https://dl.dropbox.com/s/ppip5ucbkszuhcq/Screenshot%202018-10-05%2014.28.58.jpg?dl=0)

## Set ACF Color Picker Colors
`_s_get_theme_colors`

Get the theme colors for this project. Set these first in the Sass partial then migrate them over here.

**Usage:**
``` php
<?php
function _s_get_theme_colors() {
	return array(
		esc_html__( 'Alto', '_s' )           => '#ddd',
		esc_html__( 'Black', '_s' )          => '#000',
		esc_html__( 'Blue', '_s' )           => '#21759b',
		esc_html__( 'Cod Gray', '_s' )       => '#111',
		esc_html__( 'Dove Gray', '_s' )      => '#666',
		esc_html__( 'Gallery', '_s' )        => '#eee',
		esc_html__( 'Gray', '_s' )           => '#808080',
		esc_html__( 'Gray Alt', '_s' )       => '#929292',
		esc_html__( 'Light Yellow', '_s' )   => '#fff9c0',
		esc_html__( 'Mineshaft', '_s' )      => '#333',
		esc_html__( 'Silver', '_s' )         => '#ccc',
		esc_html__( 'Silver Chalice', '_s' ) => '#aaa',
		esc_html__( 'White', '_s' )          => '#fff',
		esc_html__( 'Whitesmoke', '_s' )     => '#f1f1f1',
	);
}
?>
```

**Output:** Visual output can be seen in [ACF Content Blocks Documentation](https://github.com/WebDevStudios/wd_s/wiki/ACF-Content-Blocks#other-options).

**Location:** /inc/extras.php