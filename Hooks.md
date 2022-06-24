wd_s offers a handful of hooks and filters to tap into and customize WordPress functionality. Here is a list of what we include and how to use it in your theme.

## Adds Body Classes

`body_classes`

**Usage:**
`add_filter( 'body_class',  __NAMESPACE__ . '\body_classes' );`

**Output:**
Adds class names to the `<body>` tag based on the location, template type, or browser type.

**Location:** `/inc/hooks.php`

## Flush Categorized Blog Transient

`_s_category_transient_flusher`

Flush out the transients used in _s_categorized_blog.

**Usage:** `<?php add_action( 'save_post', '_s_category_transient_flusher' ); ?>`

**Output:** No output. By hooking into `save_post`, we are assured that the transient is flushed each time a post is saved.

**Location:** `/inc/hooks.php`

## Custom Read More Link

`_s_content_more_link`

Customize "Read More" string on <!-- more --> with the_content();

**Usage:**

``` php
function _s_content_more_link() {
 return ' <a class="more-link" href="' . get_permalink() . '">' . esc_html__( 'Read More', '_s' ) . '...</a>';
}
add_filter( 'the_content_more_link', '_s_content_more_link' );
```

**Output:** `<a class="more-link" href="http://wdunderscores.dev/2013/03/15/more-tag/">Read More…</a>`

**Location:** `/inc/hooks.php`

## Custom Excerpt More Output

`_s_excerpt_more`

Customize the [...] on `the_excerpt()`

**Usage:**

``` php
function _s_excerpt_more( $more ) {
 return sprintf( ' <a class="more-link" href="%1$s">%2$s</a>', get_permalink( get_the_ID() ), esc_html__( 'Read more...', '_s' ) );
}
add_filter( 'excerpt_more', '_s_excerpt_more' );
```

**Output:** `<a class="more-link" href="http://wdunderscores.dev/2013/01/11/markup-and-formatting/">Read more…</a>`

**Location:** `/inc/hooks.php`

## Filter Content Output

`_s_get_the_content`

Filters WYSIWYG content with the_content filter.

**Usage:**

``` php
function _s_get_the_content( $content ) {

 // Bail if no content exists.
 if ( empty( $content ) ) {
  return;
 }
 // Returns the content.
 return $content;
}
add_filter( 'the_content', '_s_get_the_content', 20 );
```

**Location:** `/inc/hooks.php`

## Add SVG Support

`_s_custom_mime_types`

Add custom mime types to allow for uploading SVG images.

**Usage:**

``` php
function _s_custom_mime_types( $mimes ) {
 $mimes['svg']  = 'image/svg+xml';
 $mimes['svgz'] = 'image/svg+xml';
 return $mimes;
}
add_filter( 'upload_mimes', '_s_custom_mime_types' );
```

**Location:** `/inc/hooks.php`

## Add SVG Icons

`_s_include_svg_icons`

Adds SVG definitions to the footer so they can be displayed via our SVG template tag.

**Usage:**

``` php
function _s_include_svg_icons() {

 // Define SVG sprite file.
 $svg_icons = get_template_directory() . '/build/images/icons/sprite.svg';

 // If it exists, include it.
 if ( file_exists( $svg_icons ) ) {
  require_once $svg_icons;
 }
}
add_action( 'wp_footer', '_s_include_svg_icons', 9999 );
```

**Location:** `/inc/hooks.php`

## Get Header Scripts

`_s_display_customizer_header_scripts`

Get scripts from customizer field to output in the header. More info in the [Customizer Wiki](https://github.com/WebDevStudios/wd_s/wiki/Customizer).

## Get Footer Scripts

`_s_display_customizer_footer_scripts`

Get scripts from customizer field to output in the footer. More info in the [Customizer Wiki](https://github.com/WebDevStudios/wd_s/wiki/Customizer).

## OG Meta Tags

`_s_add_og_tags`

Sometimes a client doesn't use Yoast SEO or another SEO plugin. In those cases, we still want to make sure they have reliable meta tags in place to display robust post cards when content is shared via Facebook, Twitter, etc.

This hook first checks for Yoast and bails if it is active – we don't need to output 2x meta tags.

If Yoast isn't active, we build our meta tags based on a set of conditions as we go:

* Single posts and pages (but not the front page)
* Category, Tag, and Custom Taxonomy archives
* Search Results
* Blog archive
* Front page
* Post Type archives
* Media pages

**Usage:**

``` php
<?php
function _s_add_og_tags() {

 // Bail if Yoast is installed, since it will handle things.
 if ( class_exists( 'WPSEO_Options' ) ) {
  return '';
 }

 // Set a post global on single posts. This avoids grabbing content from the first post on an archive page.
 if ( is_singular() ) {
  global $post;
 }

 // Get the post content.
 $post_content = ! empty( $post ) ? $post->post_content : '';

 // Strip all tags from the post content we just grabbed.
 $default_content = ( $post_content ) ? wp_strip_all_tags( strip_shortcodes( $post_content ) ) : $post_content;

 // Set our default title.
 $default_title = get_bloginfo( 'name' );

 // Set our default URL.
 $default_url = get_permalink();

 // Set our base description.
 $default_base_description = ( get_bloginfo( 'description' ) ) ? get_bloginfo( 'description' ) : esc_html__( 'Visit our website to learn more.', '_s' );

 // Set the card type.
 $default_type = 'article';

 // Get our custom logo URL. We'll use this on archives and when no featured image is found.
 $logo_id    = get_theme_mod( 'custom_logo' );
 $logo_image = ( $logo_id ) ? wp_get_attachment_image_src( $logo_id, 'full' ) : '';
 $logo_url   = ( $logo_id ) ? $logo_image[0] : '';

 // Set our final defaults.
 $card_title            = $default_title;
 $card_description      = $default_base_description;
 $card_long_description = $default_base_description;
 $card_url              = $default_url;
 $card_image            = $logo_url;
 $card_type             = $default_type;

 // Let's start overriding!
 // All singles.
 if ( is_singular() ) {

  if ( has_post_thumbnail() ) {
   $card_image = get_the_post_thumbnail_url();
  }
 }

 // Single posts/pages that aren't the front page.
 if ( is_singular() && ! is_front_page() ) {

  $card_title            = get_the_title() . ' - ' . $default_title;
  $card_description      = ( $default_content ) ? wp_trim_words( $default_content, 53, '...' ) : $default_base_description;
  $card_long_description = ( $default_content ) ? wp_trim_words( $default_content, 140, '...' ) : $default_base_description;
 }

 // Categories, Tags, and Custom Taxonomies.
 if ( is_category() || is_tag() || is_tax() ) {

  $term_name      = single_term_title( '', false );
  $card_title     = $term_name . ' - ' . $default_title;
  $specify        = ( is_category() ) ? esc_html__( 'categorized in', '_s' ) : esc_html__( 'tagged with', '_s' );
  $queried_object = get_queried_object();
  $card_url       = get_term_link( $queried_object );
  $card_type      = 'website';

  // Translators: get the term name.
  $card_long_description = $card_description = sprintf( esc_html__( 'Posts %1$s %2$s.', '_s' ), $specify, $term_name );
 }

 // Search results.
 if ( is_search() ) {

  $search_term = get_search_query();
  $card_title  = $search_term . ' - ' . $default_title;
  $card_url    = get_search_link( $search_term );
  $card_type   = 'website';

  // Translators: get the search term.
  $card_long_description = $card_description = sprintf( esc_html__( 'Search results for %s.', '_s' ), $search_term );
 }

 if ( is_home() ) {

  $posts_page = get_option( 'page_for_posts' );
  $card_title = get_the_title( $posts_page ) . ' - ' . $default_title;
  $card_url   = get_permalink( $posts_page );
  $card_type  = 'website';
 }

 // Front page.
 if ( is_front_page() ) {

  $front_page = get_option( 'page_on_front' );
  $card_title = ( $front_page ) ? get_the_title( $front_page ) . ' - ' . $default_title : $default_title;
  $card_url   = get_home_url();
  $card_type  = 'website';
 }

 // Post type archives.
 if ( is_post_type_archive() ) {

  $post_type_name = get_post_type();
  $card_title     = $post_type_name . ' - ' . $default_title;
  $card_url       = get_post_type_archive_link( $post_type_name );
  $card_type      = 'website';
 }

 // Media page.
 if ( is_attachment() ) {
  $attachment_id = get_the_ID();
  $card_image    = ( wp_attachment_is_image( $attachment_id ) ) ? wp_get_attachment_image_url( $attachment_id, 'full' ) : $card_image;
 }

 ?>
 <meta property="og:title" content="<?php echo esc_attr( $card_title ); ?>" />
 <meta property="og:description" content="<?php echo esc_attr( $card_description ); ?>" />
 <meta property="og:url" content="<?php echo esc_url( $card_url ); ?>" />
 <meta property="og:image" content="<?php echo esc_url( $card_image ); ?>" />
 <meta property="og:site_name" content="<?php echo esc_attr( $default_title ); ?>" />
 <meta property="og:type" content="<?php echo esc_attr( $card_type ); ?>" />
 <meta name="description" content="<?php echo esc_attr( $card_long_description ); ?>" />
 <?php
}
add_action( 'wp_head', '_s_add_og_tags' );
?>
```

**Output:**

``` html
<meta property="og:title" content="Featured Image (Vertical) - wd_s" />
<meta property="og:description" content="This post should display a featured image, if the theme supports it. Non-square images can provide some unique styling issues. This post tests a vertical featured image." />
<meta property="og:url" content="https://wdunderscores.test/2013/03/15/featured-image-vertical/" />
<meta property="og:image" content="https://wdunderscores.test/wp-content/uploads/2013/03/featured-image-vertical.jpg" />
<meta property="og:site_name" content="wd_s" />
<meta property="og:type" content="article" />
<meta name="description" content="This post should display a featured image, if the theme supports it. Non-square images can provide some unique styling issues. This post tests a vertical featured image." />
```

**Location:** `/inc/hooks.php`

## Remove Archive Title Defaults

`_s_remove_archive_title_prefix`

Removes or Adjusts the prefix on category archive page titles.

**Usage:**
`add_filter( 'get_the_archive_title', '_s_remove_archive_title_prefix' );`

**Output:**
Archive or Category title as archive name with no suffix.

## Remove Empty `p` Tags From Gutenberg

`_s_remove_empty_p_tags_from_content`

Disables wpautop to remove empty p tags in rendered Gutenberg blocks.

**Usage:**

``` php
function _s_remove_empty_p_tags_from_content( $content ) {

 // If we have blocks in place, don't add wpautop.
 if ( has_blocks() ) {
  return $content;
 }

 return wpautop( $content );
}
remove_filter( 'the_content', 'wpautop' );
add_filter( 'the_content', '_s_remove_empty_p_tags_from_content' );
```

**Location:** `/inc/hooks.php`

## Add Chrome Lazy Loading

`_s_add_chrome_lazy_loading_to_images`

Adds support for lazy loading images in Chrome.

**Usage:**

``` php
function _s_add_chrome_lazy_loading_to_images( $attr ) {

 $attr['loading'] = 'lazy';

 return $attr;
}
add_filter( 'wp_get_attachment_image_attributes', '_s_add_chrome_lazy_loading_to_images' );
```

**Location:** `/inc/hooks.php`

## Add Lazy Loading Image Attribute Support

`_s_allow_img_attributes`

Adds `loading` as a supported tag when adding images to content to support lazy loading.

**Usage:**

``` php
function _s_allow_img_attributes( $allowedposttags ) {

 $allowedposttags['img'] = array(
  'loading' => true,
  'width'   => true,
  'height'  => true,
  'src'     => true,
  'class'   => true,
  'srcset'  => true,
  'alt'     => true,
  'title'   => true,
 );

 return $allowedposttags;
}
add_filter( 'wp_kses_allowed_html', '_s_allow_img_attributes', 1 );
```

**Location:** `/inc/hooks.php`

## Add Lazy Loading To Image Block

`_s_add_lazy_loading_to_image_block`

Filters the output of blocks to add Chrome native lazy loading.

**Usage:**

``` php
function _s_add_lazy_loading_to_image_block( $block_content, $block ) {

 // We only want to filter core blocks here, because our custom blocks are handled differently.
 if ( $block['blockName'] && strpos( $block['blockName'], 'core/' ) === false ) {
  return $block_content;
 }

 $block_content = str_replace( '<img', '<img loading="lazy"', $block_content );

 return $block_content;
}
add_filter( 'render_block', '_s_add_lazy_loading_to_image_block', 10, 2 );
```

**Location:** `/inc/hooks.php`
