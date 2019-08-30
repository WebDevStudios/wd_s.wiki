With the advent of ACF 5.8, we no longer need to rely on Flexible Content Blocks to utilize our blocks on a specific page template. In fact, we no longer need a special page template at all as long as Gutenberg is enabled on our desired post types.

## Group: Reusable Block Options

There are a handful of Groups we use to add the same fields to all of our blocks (i.e., Background Options, Other Options). Rather than creating these fields individually for each new block, we’ve created Groups which we can then clone in each block.

Our Groups include:
*   Background Options
*   Color Picker
*   Display Options
*   Other Options

These Groups are set to **Inactive **in the Field Group settings. Other than the Color Picker, which is included in Display Options, each Group begins with a **Tab **before its individual fields. This gives us the ability to utilize an accordion-style layout in the Inspector Panel.

Below is an example of a Group’s setup:

![Background Options Field Group](https://dl.dropbox.com/s/9p00stbxe0l4xsm/Screenshot%202019-08-09%2011.26.02.jpg?dl=0)

## Field: Reusable Fields

From time to time, you may have a need for a single field to be registered and used on several blocks. Why not just add that field every single time? Isn’t it almost the same amount of work as adding it as a standalone Field Group then adding it as a Clone Field on each individual block? Probably.

A problem could arise, though, if someone names their field differently in one block than in another and expects a template tag looking for a specific field name to still work flawlessly.

Let’s walk through our situation.

We have a single **Field** at the moment – **Fields: Button**.

Within this Field Group exists a single Link field called `button_link`.

In our Hero and Call To Action blocks, we’re calling this Field Group as a Clone Field:

![Button Field Group](https://dl.dropbox.com/s/vmdm0esluvmn8do/Screenshot%202019-08-09%2011.33.34.jpg?dl=0)

Then, in our template tag, we’re looking for `button_link` to build out our custom link output:

```
/**
 * Get link markup from button/link array.
 *
 * @param array $args defaults args - link array and whether or not to append button class.
 * @author jomurgel <jo@webdevstudios.com>
 * @since NEXT
 *
 * @return string button markup.
 */
function _s_get_link( $args = array() ) {

	// Defaults.
	$defaults = array(
		'button' => false, // display as button?
		'class'  => '',
		'link'   => get_field( 'button_link' ),
	);

	// Parse those args.
	$args = wp_parse_args( $args, $defaults );

	// Make args pretty readable and default.
	$button_array = $args['link'] ?: $defaults['link'];

	// Start output buffer.

	ob_start();

	if ( ! is_array( $button_array ) ) {
		ob_get_clean();
		return;
	}

	// Append button class if button exists.
	$classes = $args['button'] ? ' button' : '';

	// Append class.
	$classes .= ' ' . $args['class'];

	// Get title else default to "Read More".
	$title = _s_has_array_key( 'title', $button_array ) ? $button_array['title'] : esc_html__( 'Read More', '_s' );

	// Get url.
	$url = _s_has_array_key( 'url', $button_array ) ? $button_array['url'] : '';

	// Get target, else default internal.
	$target = _s_has_array_key( 'target', $button_array ) ? $button_array['target'] : '_self';
	?>

	<a href="<?php echo esc_url( $url ); ?>" class="<?php echo esc_attr( $classes ); ?>" target="<?php echo esc_attr( $target ); ?>"><?php echo esc_html( $title ); ?></a>

	<?php

	// Return output buffer value.
	return ob_get_clean();
}
```

Since `button_link` is the default value for our field name, we simply need to call the following in blocks where we’re using the cloned Field Group:

```
_s_display_link(
    array(
        'button' => true,
        'class'  => 'button-cta',
    )
);
```

The template tag will do the rest for us! Now, we don’t need to worry about naming the fields in our individual blocks the same every single time or even explicitly calling that field in our block output. The real work comes in when we call the **Fields: Button **field group and pull the data based on its name.

## Block: Individual Blocks

This is where the nuts and bolts of each individual block live. There isn’t anything special about creating a block that you haven’t experienced before if you’ve used ACF. You’ll simply add fields as usual to build out each block.

There are, however, a couple of changes that must be noted.

In ACF’s **Location **field, there is a new option called **Block**. You’ll need to set your Field Group to display for the correct block. The list of blocks comes directly from the `title` field for each block registered in your theme.

![ACF Location Field](https://dl.dropbox.com/s/5hl575nosoqyx99/Screenshot%202019-08-09%2011.37.46.jpg?dl=0)

Finally, you’ll need to be sure **Active **is set to **Yes**. When using the Flexible Content Block system previously, blocks were always Inactive so that they wouldn’t display on pages outside of the context of their inclusion in the Flexible Content Block Field Group. Now, since we want to allow our blocks to display everywhere Gutenberg is available, this must be set to **Yes**.

![ACF Active Toggle](https://dl.dropbox.com/s/69o5hwmf5r1h97h/Screenshot%202019-08-09%2011.39.21.jpg?dl=0)

## Add Theme Colors To Gutenberg

Every theme will have its own color palette. For us, we use those colors in a number of different ways. The first, of course, is to add them to our Sass colors partial for use throughout our stylesheets.

Sometimes we need those colors in the rest of the theme, too, though. Our colors are defined in a template tag called `_s_get_theme_colors`. We use this function to build out our reusable Color Picker field in ACF.

For Gutenberg, though, we need to take a couple of extra steps. Rather than creating the same type of template tag where we’re copying and pasting an array, we’re converting `_s_get_theme_colors` to a brand new array suited for Gutenberg with this function:

```
/**
 * Copies our ACF color settings into an array readable by Gutenberg's color picker.
 *
 * @return array $gutenberg_colors The Gutenberg-ready array
 * @author Corey Collins
 */
function _s_get_theme_colors_gutenberg() {

	// Grab our ACF theme colors.
	$colors = _s_get_theme_colors();

	if ( ! $colors ) {
		return array();
	}

	foreach ( $colors as $key => $color ) {

		$gutenberg_colors[] = array(
			'name'  => esc_html( $key ),
			'slug'  => sanitize_title( $key ),
			'color' => esc_attr( $color ),
		);
	}

	return $gutenberg_colors;
}
```

Then, in our `after_theme_setup` hook, we add theme support for the editor color palette using our newly-created array:

```add_theme_support( 'editor-color-palette', _s_get_theme_colors_gutenberg() );```

Now when we add our custom Color Picker to a Gutenberg block, our previously defined theme colors will be pulled in and ready for use. Take a look at our [Sass Mixins]([https://github.com/WebDevStudios/wd_s/wiki/Sass-Mixins](https://github.com/WebDevStudios/wd_s/wiki/Sass-Mixins)) to see how our color variables come into play to create classes for easy styling.