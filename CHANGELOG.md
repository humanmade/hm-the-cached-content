# Changelog

## v0.4.1

- Only skip the cache on previews for users who can edit the post. `is_preview()` is true whenever `?preview=true` is in the URL, so any visitor could bypass the cache.
- Adds a `cached_content_skip_cache_for_preview` filter for sites that show previews to people without edit rights.

## v0.4.0

- Skip the cache on previews. A preview could serve content cached up to 5 minutes earlier, and a preview of a published post could write unsaved changes into the cache shared by everyone who views that post.

## v0.3.0

- Prevent inline block styles from being dropped from cached content. Inline CSS attached to style handles registered before the render (e.g. on `init`) was never captured, and certain handles lost their registration when rendering from cache.
- Defer replaying cached style changes until after `wp_enqueue_scripts` so that restored styles load after core global styles and override them correctly.

## v0.2.0

- Adds two new hooks that can be used to handle custom data like global state when rendering cached content: `cached_content_data` filter to add additional data to the cached object, and `cached_content_output` to handle this data when rendering the output.
- Adds a `cached_content_cache_key` filter around the key used to cache a post's content.

## v0.1.0

- Initial release: implement a `the_cached_content()` method for fragment-caching page content (default 5 minutes), and automatically restore all block-enqueued styles, scripts, and inline CSS when cached content is served.
