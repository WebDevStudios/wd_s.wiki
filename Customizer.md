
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

![screenshot 2018-11-27 13 24 58](https://user-images.githubusercontent.com/5230729/49109421-dda55580-f247-11e8-870d-b24af26d4b65.jpg)

## Social Links

wd_s currently offers Facebook, Instagram, LinkedIn, and Twitter. Enter associated URLs here, leave blank if not applicable or desired to appear.

This is utilized with `print_social_network_links()` within the [inc/template-tags/print-social-network-links.php](https://github.com/WebDevStudios/wd_s/wiki/Template-Tags#display-social-links-via-customizer) file.

![screenshot 2018-11-27 13 25 42](https://user-images.githubusercontent.com/5230729/49109441-f1e95280-f247-11e8-83ba-42a9620805c2.jpg)

## Footer Customization

The text added here will show up beneath the menu in the footer. If you would like to adjust the mark-up, it is within `print_copyright_text()` in the [inc/template-tags/print-copyright-text.php](https://github.com/WebDevStudios/wd_s/wiki/Template-Tags#display-copyright-text) file.

![screenshot 2018-11-27 13 26 09](https://user-images.githubusercontent.com/5230729/49109474-03325f00-f248-11e8-80f1-a22ccdf8b383.jpg)

Use of the [Copyright Shortcode](https://github.com/WebDevStudios/wd_s/wiki/Extras#copyright-year-shortcode) is encouraged.