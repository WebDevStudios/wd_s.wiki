We do a lot with post meta. All of our ACF Global Content Blocks, for instance, are saved as post meta. The problem is, though, that WordPress' default search doesn't crawl through _any_ post meta which means any content saved via Global Content Blocks will never be surfaced when using WP's default search functionality.

This set of filters allows WP to search through all of the post meta so anything included in a Global Content Block will now be found when using the basic WP search form without any additional plugins.

But, sometimes we _do_ use plugins to boost search functionality. In that case, this file can easily be removed if it becomes unnecessary for the project or would otherwise cause a conflict.

Thanks to [@kellenmace](https://github.com/kellenmace) for vetting these functions before they were added to the theme.

## Files
The main file holds all of the actual functionality with a `require` in our main `functions.php` file to call the file.

**Location:**  
functions.php  
/inc/acf-search.php

## Join Tables
`_s_search_join`

Join posts and postmeta tables.

**Usage:**
``` php
function _s_search_join( $join ) {
	global $wpdb;

	if ( is_search() ) {
		$join .= ' LEFT JOIN ' . $wpdb->postmeta . ' ON ' . $wpdb->posts . '.ID = ' . $wpdb->postmeta . '.post_id ';
	}

	return $join;
}
add_filter( 'posts_join', '_s_search_join' );
```

**Location:** /inc/acf-search.php

## Modify Search Query
`_s_search_where`

Modify the search query with posts_where.

**Usage:**
``` php
function _s_search_where( $where ) {
	global $pagenow, $wpdb;

	if ( is_search() ) {
		$where = preg_replace(
			'/\(\s*' . $wpdb->posts . '.post_title\s+LIKE\s*(\'[^\']+\')\s*\)/',
			'(' . $wpdb->posts . '.post_title LIKE $1) OR (' . $wpdb->postmeta . '.meta_value LIKE $1)',
			$where
		);
	}

	return $where;
}
add_filter( 'posts_where', '_s_search_where' );
```

**Location:** /inc/acf-search.php

## Prevent Duplicates
`_s_search_distinct`

Prevent duplicates.

**Usage:**
``` php
function _s_search_distinct( $where ) {
	global $wpdb;

	if ( is_search() ) {
		return 'DISTINCT';
	}

	return $where;
}
add_filter( 'posts_distinct', '_s_search_distinct' );
```

**Location:** /inc/acf-search.php