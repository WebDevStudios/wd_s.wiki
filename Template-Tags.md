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

## Return SVG Image
`_s_get_svg`

Return SVG markup for a supplied set of arguments. Can be echoed or stored as a variable.

**Usage:**
```
<?php
$icon = _s_get_svg( array(
		'icon'  => 'facebook-square',
		'title' => __( 'Facebook square icon', '_s' ),
		'desc'  => __( 'A rounded square version of the Facebook logo', '_s' ),
	)
);

echo $icon;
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

## Echo SVG Image
`_s_do_svg`

Echo SVG markup for a supplied set of arguments.

Usage:
```
<?php
_s_do_svg( array(
		'icon'  => 'facebook-square',
		'title' => __( 'Facebook square icon', '_s' ),
		'desc'  => __( 'A rounded square version of the Facebook logo', '_s' ),
	)
);
?>
```

Output:
```
<svg class="icon icon-facebook-square" aria-hidden="true">
	<title>Facebook square icon</title>
	<desc>A rounded square version of the Facebook logo</desc>
	<use xlink:href="#icon-facebook-square"></use>
</svg>
```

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
`_s_get_post_image`

Get an image, no matter what. If no featured image is set, a fallback image will be used in its place.

The template tag takes a parameter for the desired image size.

Usage: `<?php echo _s_get_post_image( 'thumbnail' ); ?>`

Output: `<img src="http://wdunderscores.dev/wp-content/themes/wd_s/assets/images/placeholder.png" class="attachment-thumbnail wp-post-image" alt="Sticky">`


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

## Return Social Share Icons
`_s_get_social_share`

Build social sharing icons. These links enable a user to share a particular post or page.

Usage: `<?php echo _s_get_social_share(); ?>`

Output:
```
<div class="social-share">
	<h5 class="social-share-title">Share This</h5>
	<ul class="social-icons menu menu-horizontal">
		<li class="social-icon">
			<a href="https://twitter.com/share?text=Sticky&amp;url=http%3A%2F%2Fwdunderscores.dev%2F2013%2F01%2F07%2Fsticky%2F" onclick="window.open(this.href, 'targetWindow', 'toolbar=no, location=no, status=no, menubar=no, scrollbars=yes, resizable=yes, top=150, left=0, width=600, height=300' ); return false;">
				<svg class="icon icon-twitter-square" aria-hidden="true"><title>Twitter</title><desc>Share on Twitter</desc><use xlink:href="#icon-twitter-square"></use></svg>					<span class="screen-reader-text">Share on Twitter</span>
			</a>
		</li>
		<li class="social-icon">
			<a href="https://www.facebook.com/sharer/sharer.php?u=http%3A%2F%2Fwdunderscores.dev%2F2013%2F01%2F07%2Fsticky%2F" onclick="window.open(this.href, 'targetWindow', 'toolbar=no, location=no, status=no, menubar=no, scrollbars=yes, resizable=yes, top=150, left=0, width=600, height=300' ); return false;">
				<svg class="icon icon-facebook-square" aria-hidden="true"><title>Facebook</title><desc>Share on Facebook</desc><use xlink:href="#icon-facebook-square"></use></svg>					<span class="screen-reader-text">Share on Facebook</span>
			</a>
		</li>
		<li class="social-icon">
			<a href="https://www.linkedin.com/shareArticle?title=Sticky&amp;url=http%3A%2F%2Fwdunderscores.dev%2F2013%2F01%2F07%2Fsticky%2F" onclick="window.open(this.href, 'targetWindow', 'toolbar=no, location=no, status=no, menubar=no, scrollbars=yes, resizable=yes, top=150, left=0, width=475, height=505' ); return false;">
				<svg class="icon icon-linkedin-square" aria-hidden="true"><title>LinkedIn</title><desc>Share on LinkedIn</desc><use xlink:href="#icon-linkedin-square"></use></svg>					<span class="screen-reader-text">Share on LinkedIn</span>
			</a>
		</li>
	</ul>
</div>
```

## Get Mobile Navigation Menu
`_s_get_mobile_navigation_menu`

Output the mobile navigation menu. This first looks for a menu saved to the Mobile menu; if no menu is found, we default to the Primary menu.

Usage: `<?php echo _s_get_mobile_navigation_menu(); ?>`

Output:
```
<nav id="mobile-menu" class="mobile-nav-menu">
	<button class="close-mobile-menu"><span class="screen-reader-text">Close menu</span><svg class="icon icon-close" aria-hidden="true"><title>close</title><use xlink:href="#icon-close"></use></svg></button>

	<div class="menu-menu-1-container">
		<ul id="primary-menu" class="menu dropdown mobile-nav">
			<li class="menu-item menu-item-type-custom menu-item-object-custom current-menu-item current_page_item menu-item-home menu-item-15">
				<a href="http://wdunderscores.dev/"><span>Home</span></a>
			</li>
		</ul>
	</div>
</nav>
```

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
	<li class="social-icon googleplus">
		<a href="https://plus.google.com/105579373371978156818">
			<svg class="icon icon-googleplus-square" aria-hidden="true"><title>Link to Googleplus</title><use xmlns:xlink="http://www.w3.org/1999/xlink" xlink:href="#icon-googleplus-square"></use></svg>
		<span class="screen-reader-text">Link to Googleplus</span>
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