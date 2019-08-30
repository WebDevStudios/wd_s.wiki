If you have the latest version of [Advanced Custom Fields Pro](https://www.advancedcustomfields.com/pro/), then you can take advantage of our ACF Content Blocks system. Content blocks are great way to manage visually manage blocks of content throughout your website. 

With ACF 5.8, Gutenberg blocks can be built using Advanced Custom Fields for a shorter route from imagining a block to creating a block. Utilizing ACF the same way we used it in previous versions of wd_s, we can now create Gutenberg blocks with a little bit of PHP combined with ACF’s Field Group builder.

## Available Blocks

* [Accordion](#accordion)
* [Carousel](#carousel)
* [Call To Action](#call-to-action)
* [Fifty/Fifty](#fifty-fifty)
* [Hero](#hero)
* [Recent Posts](#recent-posts)
* [Related Posts](#related-posts)

![Available Blocks](https://dl.dropbox.com/s/clfce13pof1dtr8/Screenshot%202019-08-09%2008.37.25.jpg?dl=0)

## Block Features

Each ACF Content Block supports the following:
* Background media (color, image, or mp4/webm video)
* Font color
* Scheduling

These options are in addition to native Gutenberg settings like:
* Block Width
* Custom CSS classes
* HTML Anchor (AKA custom element ID)
* Drag-n-Drop sorting


### Background Options

A quick screenshot of background options, which come standard with every content block.

![Background Options](https://dl.dropbox.com/s/72wjkkqad15brej/Screenshot%202019-08-09%2008.58.14.jpg?dl=0)

Backgrounds can be set as color, image, or video. Image and Video come with the option to add an additional slightly transparent overlay for better readability.

As backgrounds are set helper classes are added for each module:
* has-background is added when a color, image, or video is in place.
* color-as-background is added with a color selection.
* video-as-background is added when a video is selected.
* image-as-background is added with an image selection.


### Display Options

A quick screenshot of display options, which come standard with every content block.

![Display Options](https://dl.dropbox.com/s/xi65fsd5daw9573/Screenshot%202019-04-05%2014.38.22.jpg?dl=0)

The block can be set to be either full-width (to the edges of the browser) or container width (specified by the theme's `$max-width` Sass variable.

The color picker provides access to a specific set of brand colors, defined in `/inc/acf.php` at https://github.com/WebDevStudios/wd_s/blob/master/inc/acf.php#L372 and https://github.com/WebDevStudios/wd_s/blob/master/inc/acf.php#L404.

![Font Color Picker](https://dl.dropbox.com/s/zub0hpfz2s6aywe/Screenshot%202019-04-05%2014.40.34.jpg?dl=0)

The animation dropdown provides a list of [animate.css](https://daneden.github.io/animate.css/) options to animate the selected block on load.

![](https://dl.dropbox.com/s/tszm21ccoqdj76b/Screenshot%202018-10-26%2010.59.35.jpg?dl=0)

### Other Options

A quick screenshot of other options, which come standard with every content block.

![Other Options](https://dl.dropbox.com/s/hyxjv84vhdw1b0h/Screenshot%202019-04-05%2014.43.23.jpg?dl=0)

The Start and End dates allow you to schedule a block to show or to remove, as needed. Driven by the [_s_has_block_expired()](https://github.com/WebDevStudios/wd_s/blob/master/inc/acf.php#L181) function.

![](https://dl.dropbox.com/s/4yn2s7pki8q83qt/Screenshot%202018-10-26%2011.01.57.jpg?dl=0)

### Custom ID
By default, with no custom ID set, the ID will be set as the name of the block and the number of its position on the page. So if we're looking at the 4th block on a page and it's a Generic Content block, its default ID would be `generic-content-4`.

### Custom CSS Class
Set a custom CSS class if you need more specific styling or want to hook into existing styles.

## Block Details

### Accordion

The Accordion Block allows for adding several accordion items to a block to be displayed in a single column. By default, only one accordion item can be opened at a time.

![Accordion](https://dl.dropbox.com/s/ldmtuyz3t7i9s2o/Screenshot%202019-04-05%2014.51.25.jpg?dl=0)

### Call To Action

The Call To Action Block can also do everything the Hero can, except it's shorter and is intended to be placed near the footer. You could also integrate this with MailChimp or Aweber codes.

![screenshot](https://dl.dropbox.com/s/3bkk8rq0vkgxexf/Screenshot%202018-06-08%2013.42.16.png?dl=0)

### Carousel

The Carousel Block can do everything the Hero can, plus you can create up to 12 slides in a carousel. 

![Carousel Screenshot](https://dl.dropbox.com/s/jti0ifuwj7lv0qc/Screenshot%202019-04-05%2014.46.43.jpg?dl=0)

### Generic Content

The Generic Content Block is an exact replica of the standard WordPress post editor screen. It contains the TinyMCE WYSIWYG editor, plus support for media buttons, shortcodes, and oEmbeds.

![Generic Content](https://dl.dropbox.com/s/y5dopp4vtuzwk1j/Screenshot%202019-04-05%2014.47.48.jpg?dl=0)

### Hero

The Hero Block displays a big image, video, or color background; along with Title, Text, and a Button.

![screenshot](https://dl.dropbox.com/s/xitgoepniuljwlc/Screenshot%202018-06-08%2013.27.29.png?dl=0)

### Recent Posts

The Recent Posts Block will automatically display recent posts, in a grid format, in descending order, from any post, post type, or taxonomy.

![screenshot 2018-10-26 09 49 50](https://user-images.githubusercontent.com/5230729/47577592-889eb880-d904-11e8-970c-08a30acef259.jpg)

### Related Posts

The Related Posts block allows you to hand curated posts, pages, post types, or taxonomies... and display them in a 3-column grid.

![screenshot 2018-10-26 09 50 10](https://user-images.githubusercontent.com/5230729/47577599-8b011280-d904-11e8-96c4-85ec898410f2.jpg)

### Two-Column

The Two-Column Block allows you to create three different combinations of layouts. Media + Text. Text + Media. Or Text + Text via a WYSIWYG editor and media upload field.

![screenshot](https://dl.dropbox.com/s/l8qbha813kfhhdr/Screenshot%202018-06-08%2013.52.11.png?dl=0)
