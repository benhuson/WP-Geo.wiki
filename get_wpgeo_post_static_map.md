## Description

## Usage

```php
<?php echo get_wpgeo_post_static_map( $post_id, $query ); ?>
```

### Default Usage

```php
<?php
echo get_wpgeo_post_static_map( get_the_ID(), array(
	'width'   => '400',
	'height'  => '250',
	'maptype' => 'G_PHYSICAL_MAP',
	'zoom'    => 10,
) );
?>
```

### Important Note:

The width and height must be integers. A map cannot be create if either of the dimensions are a percentage. If your default map width setting is a percentage you should override this with an exact width a shown above. 

## Parameters

**$post_id**  
_(int)_ Post ID.  
_Default: The current post id_

**$query**  
_(array) (Optional)_ List of options:
* _width_ Default map width from settings.
* _height_ Default map height from settings.
* _maptype_ Map type.
* _zoom_ Map zoom.

## Return Value

Output is echoed.

## Source File

get_wpgeo_post_static_map() is located in [includes/templates.php](https://github.com/benhuson/WP-Geo/blob/master/includes/templates.php)