
## Customizer defaults
You can find a [a good overview of the Customizer](https://codex.wordpress.org/Theme_Customization_API) and its capabilities over at the Codex.

The following sections are built-in from WordPress:
* title_tagline - Site Title & Tagline (and Site Icon in WP 4.3+)
* colors - Colors
* header_image - Header Image
* background_image - Background Image
* nav - Navigation
* static_front_page - Static Front Page

## Header and Footer Scripts

Additional information in the [Hooks](https://github.com/WebDevStudios/wd_s/wiki/Hooks) documentation.

No need to install a plugin to deal with Google Analytics or other third-party scripts. Just drop them into the customizer.

## Social Links

wd_s currently offers Facebook, Instagram, LinkedIn, and Twitter. Enter associated URLs here, leave blank if not applicable or desired to appear.

This is utilized with `_s_get_social_network_links()` within the [template tags](https://github.com/WebDevStudios/wd_s/wiki/Template-Tags) file.

## Footer Customization

The text added here will show up beneath the menu in the footer. If you would like to adjust the mark-up, it is within `_s_get_copyright_text()` in the [template tags](https://github.com/WebDevStudios/wd_s/wiki/Template-Tags) file.
