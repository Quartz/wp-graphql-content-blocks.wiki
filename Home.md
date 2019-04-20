# Filter examples

### Populate `connections` with `graphql_blocks_output`

```php
/**
 * Create a MediaItem connection to core/image blocks.
 */
function add_post_connections( $blocks, $post ) {
	return array_map( function ( $block ) {
		if ( 'core/image' === $block['type'] ) {
			if ( isset( $block['attributes_raw']['id'] ) ) {
				$block['connections'][] = get_post( $block['attributes_raw']['id'] );
			}
		}

		return $block;
	}, $blocks );
}
add_filter( 'graphql_blocks_output', 'add_post_connections', 10, 2 );
```