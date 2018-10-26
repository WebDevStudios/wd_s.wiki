#Default Template Tags

wd_s offers a handful of template tags for your use right out of the box in order to take the legwork out of creating template tags to handle simple WordPress functionality. Here is a list of what we include and how to use it in your theme.

## Post Meta Information
`_s_posted_on`

Prints HTML with meta information for the current post-date/time and author.

**Usage:** `<?php _s_posted_on(); ?>`

**Output:**
```
<span class="posted-on">Posted on <a href="http://wdunderscores.dev/2013/01/07/sticky/" rel="bookmark"><time class="entry-date published updated" datetime="2013-01-07T07:07:21+00:00">January 7, 2013</time></a></span>

<span class="byline"> by <span class="author vcard"><a class="url fn n" href="http://wdunderscores.dev/author/webdevstudios/">WebDevStudios</a></span></span>
```
**Location:** /inc/template-tags.php

## Entry Footer
`_s_entry_footer`

Prints HTML with meta information for the categories, tags and comments.

**Usage:** `<?php _s_entry_footer(); ?>`

**Output:**
```
<span class="cat-links">Posted in <a href="http://wdunderscores.dev/category/sticky/" rel="category tag">Sticky</a></span>
<span class="comments-link"><a href="http://wdunderscores.dev/2013/01/07/sticky/#respond">Leave a comment</a></span>
<span class="edit-link"><a class="post-edit-link" href="http://wdunderscores.dev/wp-admin/post.php?post=1241&amp;action=edit">Edit <span class="screen-reader-text">"Sticky"</span></a></span>
```
**Location:** /inc/template-tags.php

## Is Blog Categorized?
`_s_categorized_blog`

Returns true if a blog has more than 1 category.

**Usage:**
```
<?php
if ( _s_categorized_blog() ) {
	// There are several categories
} else {
	// There is only one category
}
?>
```

**Output:** There is no output; this template tag returns `true` or `false` depending on the number of categories present on a site.

**Location:** /inc/extras.php

## Flush Categorized Blog Transient
`_s_category_transient_flusher`

Flush out the transients used in _s_categorized_blog.

**Usage:** `<?php add_action( 'save_post', '_s_category_transient_flusher' ); ?>`

**Output:** No output. By hooking into `save_post`, we are assured that the transient is flushed each time a post is saved.

**Location:** /inc/hooks.php

## Display SVG Image
`_s_display_svg`

Displays SVG markup for a supplied set of arguments.

**Usage:**
```
<?php
_s_display_svg( array(
		'icon'  => 'facebook-square',
		'title' => __( 'Facebook square icon', '_s' ),
		'desc'  => __( 'A rounded square version of the Facebook logo', '_s' ),
	)
);
?>
```

**Output:**
```
<svg class="icon icon-facebook-square" aria-hidden="true">
	<title>Facebook square icon</title>
	<desc>A rounded square version of the Facebook logo</desc>
	<use xlink:href="#icon-facebook-square"></use>
</svg>
```

**Location:** /inc/template-tags.php

## Return Trimmed Title
`_s_get_the_title`

Trim the title length. If the title length is trimmed, append the `more` value to the end of the title.

**Usage:**
```
<?php
echo _s_get_the_title( array(
		'length' => 10,
		'more'   => '...',
	)
);
?>
```

**Output:** `If this were a long post title, it would cut...`

**Location:** /inc/template-tags.php

## Custom Read More Link
`_s_content_more_link`

Customize "Read More" string on <!-- more --> with the_content();

**Usage:**
```
<?php
function _s_content_more_link() {
	return ' <a class="more-link" href="' . get_permalink() . '">' . esc_html__( 'Read More', '_s' ) . '...</a>';
}
add_filter( 'the_content_more_link', '_s_content_more_link' );
?>
```

**Output:** `<a class="more-link" href="http://wdunderscores.dev/2013/03/15/more-tag/">Read More…</a>`

**Location:** /inc/hooks.php

## Custom Excerpt More Output
`_s_excerpt_more`

Customize the [...] on `the_excerpt()`

**Usage:**
```
<?php
function _s_excerpt_more( $more ) {
	return sprintf( ' <a class="more-link" href="%1$s">%2$s</a>', get_permalink( get_the_ID() ), esc_html__( 'Read more...', '_s' ) );
}
add_filter( 'excerpt_more', '_s_excerpt_more' );
?>
```

**Output:** `<a class="more-link" href="http://wdunderscores.dev/2013/01/11/markup-and-formatting/">Read more…</a>`

**Location:** /inc/hooks.php

## Trim Excerpt Length
`_s_get_the_excerpt`

Limit the excerpt length.

**Usage:**
```
<?php
echo _s_get_the_excerpt( array(
		'length' => 10,
		'more'   => '...',
	)
);
?>
```

**Output:** `If this were the post excerpt, it would be cut...`

**Location:** /inc/template-tags.php

## Post Image
`_s_display_post_image`

Display an image, no matter what. If no featured image is set, a fallback image will be used in its place.

The template tag takes a parameter for the desired image size.

**Usage:** `<?php echo _s_display_post_image( 'thumbnail' ); ?>`

**Output:** `<img src="http://wdunderscores.dev/wp-content/themes/wd_s/assets/images/placeholder.png" class="attachment-thumbnail wp-post-image" alt="Sticky">`

**Location:** /inc/template-tags.php

## Return Post Image URI
`_s_get_post_image_uri`

Return an image URI, no matter what. If no featured image is set, a fallback image will be used in its place.

Usage: `<?php echo _s_get_post_image_uri( 'thumbnail' ); ?>`

Output: `http://wdunderscores.dev/wp-content/themes/wd_s/assets/images/placeholder.png`

## Get Attachment ID
`_s_get_attachment_id_from_url`

Get an attachment ID from it's URL.

**Usage:** `<?php echo _s_get_attachment_id_from_url( 'http://wdunderscores.dev/wp-content/uploads/2013/03/man-of-steel.jpg' ); ?>`

**Output:** `1040`

**Location:** /inc/extras.php

## Display Copyright Text
`_s_display_copyright_text`

Echo the copyright text saved in the Customizer.

**Usage:** `<?php _s_display_copyright_text(); ?>`

**Output:** `<span class="copyright-text">This is some <strong>very important</strong> copyright text and it contains <a href="http://www.webdevstudios.com" title="a link to another site">a link!</a></span>`

**Location:** /inc/template-tags.php

## Display Social Links (via Customizer)
`_s_display_social_network_links`

Display the social links saved in the [customizer](https://github.com/WebDevStudios/wd_s/wiki/Customizer).

**Usage:** `<?php _s_display_social_network_links(); ?>`

**Output:**
```
<ul class="social-icons">
	<li class="social-icon facebook">
		<a href="https://www.facebook.com/webdevstudios">
			<svg class="icon icon-facebook-square" aria-hidden="true"><title>Link to Facebook</title><use xmlns:xlink="http://www.w3.org/1999/xlink" xlink:href="#icon-facebook-square"></use></svg>
			<span class="screen-reader-text">Link to Facebook</span>
		</a>
	</li><!-- .social-icon -->
	<li class="social-icon instagram">
		<a href="http://www.instagram.com/name-here">
			<svg class="icon icon-instagram-square" aria-hidden="true"><title>Link to Instagram</title><use xmlns:xlink="http://www.w3.org/1999/xlink" xlink:href="#icon-instagram-square"></use></svg>							
			<span class="screen-reader-text">Link to Instagram</span>
		</a>
	</li><!-- .social-icon -->
	<li class="social-icon linkedin">
		<a href="https://www.linkedin.com/company/webdevstudios-llc-">
			<svg class="icon icon-linkedin-square" aria-hidden="true"><title>Link to Linkedin</title><use xmlns:xlink="http://www.w3.org/1999/xlink" xlink:href="#icon-linkedin-square"></use></svg>			
			<span class="screen-reader-text">Link to Linkedin</span>
		</a>
	</li><!-- .social-icon -->
	<li class="social-icon twitter">
		<a href="https://twitter.com/webdevstudios">
			<svg class="icon icon-twitter-square" aria-hidden="true"><title>Link to Twitter</title><use xmlns:xlink="http://www.w3.org/1999/xlink" xlink:href="#icon-twitter-square"></use></svg>					
			<span class="screen-reader-text">Link to Twitter</span>
		</a>
	</li><!-- .social-icon -->
</ul>
```

**Location:** /inc/template-tags.php

## Display Numeric Pagination
`_s_display_numeric_pagination`

Display numeric pagination on archive pages rather than the Previous/Next Posts links. This utilizes the core `paginate_links` [function](https://codex.wordpress.org/Function_Reference/paginate_links)

The template tag accepts an array of arguments to customize the markup and functionality of the links based on the Codex link above.

**Usage:** `<?php _s_display_numeric_pagination( $array ); ?>`

**Output:**
```
<nav class="pagination-container">
    <span aria-current="page" class="page-numbers current">1</span>
    <a class="page-numbers" href="https://wdunderscores.test/blog/page/2/">2</a>
    <a class="page-numbers" href="https://wdunderscores.test/blog/page/3/">3</a>
    <a class="page-numbers" href="https://wdunderscores.test/blog/page/4/">4</a>
    <a class="next page-numbers" href="https://wdunderscores.test/blog/page/2/">»</a>
</nav>
```

**Location:** /inc/template-tags.php