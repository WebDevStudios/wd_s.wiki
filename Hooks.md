wd_s offers a handful of hooks and filters to tap into and customize WordPress functionality. Here is a list of what we include and how to use it in your theme.

## Flush Categorized Blog Transient
`_s_category_transient_flusher`

Flush out the transients used in _s_categorized_blog.

**Usage:** `<?php add_action( 'save_post', '_s_category_transient_flusher' ); ?>`

**Output:** No output. By hooking into `save_post`, we are assured that the transient is flushed each time a post is saved.

**Location:** /inc/hooks.php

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
