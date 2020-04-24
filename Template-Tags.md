# Default Template Tags

wd_s offers a handful of template tags for your use right out of the box in order to take the legwork out of creating template tags to handle simple WordPress functionality. Here is a list of what we include and how to use it in your theme.

## Post Meta Information
`_s_posted_on`

Prints HTML with meta information for the current post-date/time and author.

**Usage:** `<?php _s_posted_on(); ?>`

**Output:**
``` html
<span class="posted-on">Posted on <a href="http://wdunderscores.dev/2013/01/07/sticky/" rel="bookmark"><time class="entry-date published updated" datetime="2013-01-07T07:07:21+00:00">January 7, 2013</time></a></span>

<span class="byline"> by <span class="author vcard"><a class="url fn n" href="http://wdunderscores.dev/author/webdevstudios/">WebDevStudios</a></span></span>
```
**Location:** /inc/template-tags.php

## Entry Footer
`_s_entry_footer`

Prints HTML with meta information for the categories, tags and comments.

**Usage:** `<?php _s_entry_footer(); ?>`

**Output:**
``` html
<span class="cat-links">Posted in <a href="http://wdunderscores.dev/category/sticky/" rel="category tag">Sticky</a></span>
<span class="comments-link"><a href="http://wdunderscores.dev/2013/01/07/sticky/#respond">Leave a comment</a></span>
<span class="edit-link"><a class="post-edit-link" href="http://wdunderscores.dev/wp-admin/post.php?post=1241&amp;action=edit">Edit <span class="screen-reader-text">"Sticky"</span></a></span>
```
**Location:** /inc/template-tags.php

## Display SVG Image
`_s_display_svg`

Displays SVG markup for a supplied set of arguments.

**Usage:**
``` php
_s_display_svg( array(
		'icon'         => 'facebook-square',
		'title'        => __( 'Facebook square icon', '_s' ),
		'desc'         => __( 'A rounded square version of the Facebook logo', '_s' ),
		'fill'         => '#ffff00',
		'stroke'       => '#000',
		'stroke-width' => '0.5',
		'height'       => '48',
		'width'        => '48',
	)
);
```

**Output:**
``` html
<svg height="48" width="48" fill="#ffff00" stroke="#000" stroke-width="0.5" class="icon facebook-square" aria-labelledby="title-facebook-square-icon-11064 desc-facebook-square-icon-11064" role="img">
    <title id="title-facebook-square-icon-11064">Facebook square icon</title>
    <desc id="desc-facebook-square-icon-11064">A rounded square version of the Facebook logo</desc>
    <use xlink:href="#facebook-square"></use>
</svg>
```

**Location:** /inc/template-tags.php

## Get SVG
`_s_get_svg`

Outputted by the `_s_display_svg` function and accepts the same args as above.

**Usage:**
``` php
_s_get_svg( array(
		'icon'         => 'facebook-square',
		'title'        => __( 'Facebook square icon', '_s' ),
		'desc'         => __( 'A rounded square version of the Facebook logo', '_s' ),
		'fill'         => '#ffff00',
		'stroke'       => '#000',
		'stroke-width' => '0.5',
		'height'       => '48',
		'width'        => '48',
	)
);
```

**Output**
`Stringified svg`
``` html
<svg height="48" width="48" fill="#ffff00" stroke="#000" stroke-width="0.5" class="icon facebook-square" aria-labelledby="title-facebook-square-icon-11064 desc-facebook-square-icon-11064" role="img">
    <title id="title-facebook-square-icon-11064">Facebook square icon</title>
    <desc id="desc-facebook-square-icon-11064">A rounded square version of the Facebook logo</desc>
    <use xlink:href="#facebook-square"></use>
</svg>
```



## Return Trimmed Title
`_s_get_the_title`

Trim the title length. If the title length is trimmed, append the `more` value to the end of the title.

**Usage:**
``` php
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

## Trim Excerpt Length
`_s_get_the_excerpt`

Limit the excerpt length.

**Usage:**
``` php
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

**Usage:** `<?php echo _s_get_post_image_uri( 'thumbnail' ); ?>`

**Output:** `http://wdunderscores.dev/wp-content/themes/wd_s/assets/images/placeholder.png`

## Get Attached Image Url
`_s_get_attached_image_url`

Get the URL of an image that's attached to the current post, else a placeholder image URL.

Used by `_s_get_post_image_url` output.

**Usage:**
`<?php echo _s_get_attached_image_url( 'thumbnail' ); ?>`

**Output:** `http://wdunderscores.dev/wp-content/themes/wd_s/assets/images/placeholder.png`

## Display Copyright Text
`_s_display_copyright_text`

Echo the copyright text saved in the Customizer.

**Usage:** `<?php _s_display_copyright_text(); ?>`

**Output:** `<span class="copyright-text">This is some <strong>very important</strong> copyright text and it contains <a href="http://www.webdevstudios.com" title="a link to another site">a link!</a></span>`

**Location:** /inc/template-tags.php

## Form Social URLs
`_s_get_twitter_share_url()`
`_s_get_facebook_share_url()`
`_s_get_linkedin_share_url()`

Returns social links for use in `_s_display_social_network_links` below.

## Display Social Links (via Customizer)
`_s_display_social_network_links`

Display the social links saved in the [customizer](https://github.com/WebDevStudios/wd_s/wiki/Customizer).

**Usage:** `<?php _s_display_social_network_links(); ?>`

**Output:**
``` html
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

## Display Card
`_s_display_card`

Display a card.

**Defaults:**
``` php
// Setup defaults.
$defaults = array(
	'title' => '',
	'image' => '',
	'text'  => '',
	'url'   => '',
	'class' => '',
);
```

**Usage:**
``` php
_s_display_card( $args = array(
	'title' => 'TITLE HERE',
	'image' => 'https://picsum.photos/200/300',
	'text'  => 'EXCERPT HERE',
	'url'   => 'https://google.com',
	'class' => 'classname',
) );
```

**Output:**
``` html
<div class="cell card">
    <a href="https://google.com" tabindex="-1"><img class="card-image" src="https://picsum.photos/200/300" alt="Hello world!  Hey, yeah, you world."></a>
        <div class="card-section">
            <h3 class="card-title"><a href="https://google.com">TITLE HERE</a></h3>

            <p class="card-text">EXCERPT HERE...</p>
        
            <a class="button button-card" href="https://google.com">Read More</a>
        
        </div><!-- .card-section -->
    </div>
</div><!-- .card -->
```

## Display Customizer Header Button
`_s_display_header_button`

Display header button.

**Usage:**
`_s_display_header_button()`

**Output:**
``` html
<div class="site-header-action">
    <button type="button" class="cta-button" aria-expanded="false" aria-label="Search">
        Search
    </button>

    <form method="get" class="search-form" action="https://wds.test/">
        <label for="search-field"><span class="screen-reader-text">To search this site, enter a search term</span></label>
        <input class="search-field" id="search-field" type="text" name="s" value="" aria-required="false" autocomplete="off" placeholder="Search">
        <input type="submit" id="search-submit" class="button button-search" value="Submit">
    </form>
</div>
```

As used in [header.php](https://github.com/WebDevStudios/wd_s/blob/master/header.php#L49).

## Display Numeric Pagination
`_s_display_numeric_pagination`

Display numeric pagination on archive pages rather than the Previous/Next Posts links. This utilizes the core `paginate_links` [function](https://codex.wordpress.org/Function_Reference/paginate_links)

The template tag accepts an array of arguments to customize the markup and functionality of the links based on the Codex link above.

**Usage:** `<?php _s_display_numeric_pagination( $array ); ?>`

**Output:**
``` html
<nav class="pagination-container">
    <span aria-current="page" class="page-numbers current">1</span>
    <a class="page-numbers" href="https://wdunderscores.test/blog/page/2/">2</a>
    <a class="page-numbers" href="https://wdunderscores.test/blog/page/3/">3</a>
    <a class="page-numbers" href="https://wdunderscores.test/blog/page/4/">4</a>
    <a class="next page-numbers" href="https://wdunderscores.test/blog/page/2/">»</a>
</nav>
```

**Location:** /inc/template-tags.php

## Mobile Menu
`_s_display_mobile_menu`

This displays the mobile off-canvas menu. Called in the [footer.php](https://github.com/WebDevStudios/wd_s/blob/master/footer.php#L27) partial. It does not accept any external arguments and has a set of default menu arguments.

**Defaults:**
``` php
$mobile_args = array(
	'theme_location'  => $menu_location,
	'container'       => 'div',
	'container_class' => 'off-canvas-content',
	'container_id'    => '',
	'menu_id'         => 'site-mobile-menu',
	'menu_class'      => 'mobile-menu',
	'fallback_cb'     => false,
);
```

The menu will not display unless a primary or mobile menu is set in the admin. If the primary is set, but not the mobile, it will display the primary navigation menu items. If the mobile menu is assigned, that will be displayed.

**Usage:** `<?php _s_display_mobile_menu(); ?>`

**Output:**
``` html
<div class="off-canvas-screen"></div>
<nav class="off-canvas-container" aria-hidden="true">
	<button type="button" class="off-canvas-close" aria-label="<?php esc_html_e( 'Close Menu', '_s' ); ?>">
		<span class="close"></span>
	</button>
	<div class="off-canvas-content">
		<ul id="site-mobile-menu" class="mobile-menu">
			<li class="menu-item menu-item-type-post_type menu-item-object-page menu-item-1"><a href="#">Menu Item</a></li>
		</ul>
	</div>
</nav>
```

Styles are located in [_mobile-navigation.scss](https://github.com/WebDevStudios/wd_s/blob/master/assets/sass/modules/navigation/_mobile-navigation.scss).

**Location:** /inc/template-tags.php