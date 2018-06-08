The flexible content field within ACF acts like a blank slate that you can add numerous layouts to, controlling the order. Each of these layouts can contain sub fields to extend the content of those individual layouts.

wd_s ships with markup support for Flexible Content already built out for both a generic content module and a hero block module.

`function _s_display_content_blocks()` is what adds this functionality and is located in the folder `inc/acf.php`. Organizationally, this is where ACF specific template tags are stored.

The markup for the corresponding ‘starter’ flexible content blocks are located within the theme in: `template-parts/content-blocks` (`block-generic-content.php` and `block-hero.php`).

To initialize the ability to add these modules, you’ll need to add the appropriate fields after the ACF plugin is installed and activated.

### Adding Field Groups for Flexible Content:

1.  If there isn’t already a JSON file or fields added from scaffolding, add a ‘Field Group’ for your Global Content blocks.

2.  Add "content_blocks" as a single entity under this grouping and set the type to 'flexible content'. Within this is where we will then add/define particular layouts for the modules themselves. Note that additional location rules can be added if your project needs the ability to add these flexible content modules elsewhere (ie: a particular CPT, etc.)

**Note:** `function _s_display_content_blocks()` requires this flexible content field to be named 'content_blocks' for this content to be displayed properly.

3.  As mentioned in the previous step, this Flexible Content field is where we add our layouts or modules. You can duplicate existing ones as well, if there are already similar modules you would like to use as a foundation for additional modules (ie: 50-50 blocks).

Naming-wise, this is where you want to make sure the name of your layout will match the name of your template piece within wd_s.

The fields that you add within your particular layout will be the content that is specific to that specific module.

### Naming New Modules:

To add additional modules and have them show up properly within the dashboard, the template part name **MUST** match the layout ID/name.

For example, if creating a module that would display a certain number of blog posts, the module might be named: `block-recent_posts.php`. There needs to be a dash following block- . If the name is multiple words, use underscores for the rest of the file name.

**Note:** If multiple people are working within the flexible content section and adding new layouts, there is a high probability of overlap and merge conflicts with this file.