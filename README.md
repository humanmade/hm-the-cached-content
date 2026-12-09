# the_cached_content()

This repository defines a template function to fragment-cache the entire `the_content()` output in a transient for a given post object.

Any block assets (scripts and styles) which are registered or enqueued during content rendering are tracked and stored in the same transient alongside the rendered content and re-injected into the global scripts registry when rendered content is used, so that conditional asset dependency includes like block scripts continue to work even when blocks are not `->render()`d during page generation.

Previews render `the_content()` directly and never touch the cache, so editors see their latest changes. This only applies to users who can edit the post being previewed, since anyone can add `?preview=true` to a URL.

If your site lets people without edit rights view previews (for example with a public preview link), use the `cached_content_skip_cache_for_preview` filter to include them:

```php
add_filter( 'cached_content_skip_cache_for_preview', function ( bool $skip_cache, int $post_id ) : bool {
	return $skip_cache || my_site_is_valid_public_preview( $post_id );
}, 10, 2 );
```

## Installation

This project can be installed using Composer as `humanmade/the-cached-content`.
