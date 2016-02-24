## Theme Incompatibility Fixes

### CSS Image max-width

Themes that set the max-width of images in their stylesheet can cause the Google Maps to display weirdly or not at all. The following fix is included in the WP Geo plugin that fixes this issue:

```
div.wp_geo_map img {
	max-width:none;
}
```

The side effect of this fix is that if you have opted for the Google map to show a scale in the WP Geo settings, the scale may not appear correctly on the map. If it is important for you show the scale on the map, try removing the above style from the WP Geo stylesheet. If this breaks your WordPress Theme, check your Theme’s stylesheet and try removing any styles that set the max-width of images.

## Incompatible Themes

The following themes seem to be incompatible with WP Geo and currently have no fixes. If you can figure out why, please let me know.

* [Monotone](http://wordpress.org/extend/themes/monotone)
* [NewsTheme](http://www.wpthemedesigner.com/2009/01/13/news-theme/) by [WPThemeDesigner.com](http://www.wpthemedesigner.com/)