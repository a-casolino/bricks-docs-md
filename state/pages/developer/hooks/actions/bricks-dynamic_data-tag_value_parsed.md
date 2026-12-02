*Runs after Bricks parses a dynamic data tag value.*

Runs after Bricks resolves a dynamic data tag through its provider rendering path. This action is for observing or reacting to the parsed value; it does not change the returned value.

Since Bricks 2.5, a matching [tag-specific render hook](https://academy.bricksbuilder.io/developer/hooks/filters/bricks-dynamic_data-render_tag-tag/) bypasses that provider path. This action does not run for its result unless the callback explicitly delegates back to provider rendering.

## Parameters

- `$value` (mixed): The parsed dynamic data value.
- `$tag` (string): The parsed tag name.
- `$original_tag` (string): The original dynamic data tag before parsing.
- `$args` (array): Parsed tag arguments.
- `$post` (WP_Post|int|null): The post context used while parsing.
- `$context` (string): The render context, such as text, link, or image.
- `$provider` (string|null): The provider that resolved the tag, when available.

## Example usage

```php
add_action( 'bricks/dynamic_data/tag_value_parsed', function( $value, $tag, $original_tag, $args, $post, $context, $provider ) {
    // Log or inspect parsed dynamic data values.
}, 10, 7 );
```