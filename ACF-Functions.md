# ACF Functions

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

## Block Registration

`_s_acf_init`

It’s what makes ACF + Gutenberg Blocks possible. This handles registering our blocks for use in the theme.

```
function _s_acf_init() {
	$supports = array(
		'align'  => array( 'wide', 'full' ),
		'anchor' => true,
	);

	// Register our Accordion block.
	acf_register_block_type(
		array(
			'name'            => 'wds-accordion',
			'title'           => esc_html__( 'Accordion', '_s' ),
			'description'     => esc_html__( 'A custom set of collapsable accordion items.', '_s' ),
			'render_callback' => '_s_acf_block_registration_callback',
			'category'        => 'wds-blocks',
			'keywords'        => array( 'accordion', 'wds' ),
			'mode'            => 'preview',
			'enqueue_assets'  => '_s_acf_enqueue_accordion_scripts',
			'align'           => 'wide',
			'supports'        => $supports,
		)
	);
}
add_action( 'acf/init', '_s_acf_init' );
```

Make special note of the `name` value. You’ll need to name your template file to match this. For example: `block-wds-accordion.php`.


## Callback Registration

### _s_acf_block_registration_callback

This determines what happens when a block is loaded. Is it expired? If so, display a message telling the user so. Then, call for the template based on the slug (`name`) of the block set in the Block Registration section above.

```
/**
 * Our callback function – this looks for the block based on its given name.
 * Name accordingly to the file name!
 *
 * @param array $block The block details.
 * @return void Bail if the block has expired.
 * @author Corey Collins
 */
function _s_acf_block_registration_callback( $block ) {

	// Convert the block name into a handy slug.
	$block_slug = str_replace( 'acf/', '', $block['name'] );

	// If the block has expired, then bail! But only on the frontend, so we can still see and edit the block in the backend.
	if ( ! is_admin() && _s_has_block_expired(
		array(
			'start_date' => strtotime( $block['data']['other_options_start_date'], true ),
			'end_date'   => strtotime( $block['data']['other_options_end_date'], true ),
		)
	) ) {
		return;
	}
	_s_display_expired_block_message();

	// Include our template part.
	if ( file_exists( get_theme_file_path( '/template-parts/content-blocks/block-' . $block_slug . '.php' ) ) ) {
		include get_theme_file_path( '/template-parts/content-blocks/block-' . $block_slug . '.php' );
	}
}
```

## Block Category Registration

You’ll notice in our Block Registration that we’re adding our block to the `wds-blocks` category. In order for that to work and display as expected, we need to register the category.

```
/**
 * Adds a WDS Block category to the Gutenberg category list.
 *
 * @param array  $categories The existing categories.
 * @param object $post The current post.
 * @return array The updated array of categories.
 * @author Corey Collins
 */
function _s_add_block_categories( $categories, $post ) {

	return array_merge(
		$categories,
		array(
			array(
				'slug'  => 'wds-blocks',
				'title' => esc_html__( 'WDS Blocks', '_s' ),
			),
		)
	);
}
add_filter( 'block_categories', '_s_add_block_categories', 10, 2 );
```

Now, our blocks will display in their own section within the Block Inserter.

## Enqueue Backend Styles

We want our blocks to look good on the backend. Here, we’re simply enqueueing a stylesheet to be used on the backend when using Gutenberg.

```
/**
 * Enqueues a stylesheet for backend block styles.
 *
 * @return void Bail if we're not in the dashboard.
 * @author Corey Collins
 */
function _s_acf_enqueue_backend_block_styles() {

	if ( ! is_admin() ) {
		return;
	}

	// Enqueue styles here, eventually. And scripts. Need to look at a good way of enqueuing things smartly on the backend without having to enqueue the whole of project.js, for instance.
	wp_enqueue_style( 'wds-gutenberg-blocks', get_template_directory_uri() . '/gutenberg-blocks-style.css', array(), '1.0.0' );
}
```

## Enqueue Carousel Scripts

Some blocks require more scripts and styles to work. One block in particular is the Carousel block, which requires us to enqueue our carousel scripts and styles. This is called in `enqueue_assets` for our Carousel block registration in [file].

```
/**
 * Enqueues carousel scripts.
 *
 * @return void
 * @author Corey Collins
 */
function _s_acf_enqueue_carousel_scripts() {

	if ( ! is_admin() ) {
		return;
	}

	_s_acf_enqueue_backend_block_styles();
	wp_register_style( 'slick-carousel', get_template_directory_uri() . '/assets/bower_components/slick-carousel/slick/slick.css', null, '1.8.1' );
	wp_register_script( 'slick-carousel-js', get_template_directory_uri() . '/assets/bower_components/slick-carousel/slick/slick.min.js', array( 'jquery' ), '1.8.1', true );
    wp_enqueue_style( 'slick-carousel' );
    wp_enqueue_script( 'slick-carousel-js' );
	wp_enqueue_script( 'wds-block-js', get_template_directory_uri() . '/assets/scripts/project.js', array( 'slick-carousel-js' ), '1.0.0', true );
}
```

## Enqueue Accordion Scripts

Much like the Carousel, our Accordion requires a little extra JS to do its thing on the backend.

```
/**
 * Enqueues accordion scripts.
 *
 * @return void
 * @author Corey Collins
 */
function _s_acf_enqueue_accordion_scripts() {

	if ( ! is_admin() ) {
		return;
	}

	_s_acf_enqueue_backend_block_styles();
	wp_enqueue_script( 'wds-block-js', get_template_directory_uri() . '/assets/scripts/project.js', array( 'jquery' ), '1.0.0', true );
}
```

## Get Block Alignment

We have 2 options for block alignment: Wide and Full. With this function, we’re able to grab the value from our block so we can add it as a class.

```
/**
 * Returns the alignment set for a content block.
 *
 * @param array $block The block settings.
 * @return string The class, if one is set.
 * @author Corey Collins
 */
function _s_get_block_alignment( $block ) {

	if ( ! $block ) {
		return;
	}

	return ! empty( $block['align'] ) ? ' align' . esc_attr( $block['align'] ) : 'alignwide';
}
```

## Get Block Classes

Since we can add custom classes to our blocks, we need a way to grab those classes. With this function, we’re able to retrieve any custom classes added to a block.

```
/**
 * Returns the class names set for a content block.
 *
 * @param array $block The block settings.
 * @return string The class, if one is set.
 * @author Corey Collins
 */
function _s_get_block_classes( $block ) {

	if ( ! $block ) {
		return;
	}

	$classes  = '';
	$classes  = _s_get_block_expired_class();
	$classes .= ! empty( $block['className'] ) ? ' ' . esc_attr( $block['className'] ) : '';
	return $classes;
}
```

## Get Block ID

Utilizing the core Anchor Name field that comes with Gutenberg blocks, we use this function to grab our ID (if one is set) so we can use it for each of our blocks. If no custom ID is added, each block receives an ID made up of `block-` plus its unique block identifier. An example default ID would be `block-5d36213f34675`.

```
/**
 * Returns the ID (anchor link field) set for a content block.
 *
 * @param array $block The block settings.
 * @return string The ID, if one is set.
 * @author Corey Collins
 */
function _s_get_block_id( $block ) {

	if ( ! $block ) {
		return;
	}

	return empty( $block['anchor'] ) ? str_replace( '_', '-', $block['id'] ) : esc_attr( $block['anchor'] );
}
```

## Get Expired Class

This function works exclusively on the backend. On the frontend, we never see expired blocks – they’re expired, so they never display. On the backend, though, we want to be able to display expired blocks with special styles and a message to let the user know the block has expired. This function returns a class of `block-expired` to be added to expired blocks on the backend.

```
/**
 * Returns a class to be used for expired blocks.
 *
 * @return string The class, if one is set.
 * @author Corey Collins
 */
function _s_get_block_expired_class() {

	if ( ! is_admin() ) {
		return;
	}

	$other_options = get_sub_field( 'other_options' ) ? get_sub_field( 'other_options' ) : get_field( 'other_options' )['other_options'];

	if ( _s_has_block_expired(
		array(
			'start_date' => $other_options['start_date'],
			'end_date'   => $other_options['end_date'],
		)
	) ) {
		return ' block-expired';
	}
}
```

## Display Expired Message

Working in concert with our Get Expired Class function, this will display the message to let users know their block has expired on the backend.

```
/**
 * Displays a message for the user on the backend if a block is expired.
 *
 * @return void Bail if the block isn't expired.
 * @author Corey Collins
 */
function _s_display_expired_block_message() {

	if ( ! _s_get_block_expired_class() ) {
		return;
	}
	?>

	<div class="block-expired-message">
		<span class="block-expired-text"><?php esc_html_e( 'Your block has expired. Please change or remove the Start and End dates under Other Options to display your block on the frontend.', '_s' ); ?></span>
	</div>

	<?php
}
```