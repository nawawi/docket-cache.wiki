[`WP-CLI`](http://wp-cli.org/) is the official command-line interface for WordPress. The Docket Cache extends default `wp cache` command with additional subcommands. The following command supported:

The following commands are supported:

**`wp cache status`**

Show the Docket object cache status.

**`wp cache enable`**

Enables the Docket object cache. The default behavior is to create the object cache drop-in and replace any object cache drop-in is present.

**`wp cache disable`**

Disables the Docket object cache. The default behavior is to delete the object cache drop-in unless an unknown object cache drop-in is present.

**`wp cache update`**

Updates the Docket object cache drop-in. The default behavior is to overwrite any existing object cache drop-in.

**`wp cache flush`**

Flushes the object cache.

**`wp cache preload`**

Run cache preloading.