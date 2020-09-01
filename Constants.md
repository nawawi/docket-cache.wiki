Constants are like variables except that once they are defined they cannot be changed or undefined. In order to change the behavior of Docket Cache, the following [PHP constants](https://www.w3schools.com/php/php_constants.asp) can be defined in your [wp-config.php](https://wordpress.org/support/article/editing-wp-config-php/) file.


### `DOCKET_CACHE_MAXTTL`

Maximum cache time-to-live in seconds, if expiry key `0`.   
Default: 28 days = 28 x 86400
```php
define('DOCKET_CACHE_MAXTTL', 2419200); 
```

### `DOCKET_CACHE_SIZE`

Set the maximum size of the cache file in bytes.  
Default: 3MB. 1MB = 1048576 bytes    

```php
define('DOCKET_CACHE_SIZE', 3145728);
```

### `DOCKET_CACHE_PATH`

Set the cache directory.  
Default:
```php
define('DOCKET_CACHE_PATH', WP_CONTENT_DIR.'/cache/docket-cache');
```

### `DOCKET_CACHE_FLUSH_DELETE`

By default Docket Cache only empty the cache file. Set to true to delete the cache file.  
Default:
```php
define('DOCKET_CACHE_FLUSH_DELETE', false);
```

### `DOCKET_CACHE_GLOBAL_GROUPS`

Lists of cache groups that share cache with other sites in a Multisite setup.  
Default:
```php
define('DOCKET_CACHE_GLOBAL_GROUPS',
  [
    'blog-details',
    'blog-id-cache',
    'blog-lookup',
    'global-posts',
    'networks',
    'rss',
    'sites',
    'site-details',
    'site-lookup',
    'site-options',
    'site-transient',
    'users',
    'useremail',
    'userlogins',
    'usermeta',
    'user_meta',
    'userslugs'
  ]
);
```

### `DOCKET_CACHE_IGNORED_GROUPS`

List of cache groups that should not be cached.  
Default:
```php
define('DOCKET_CACHE_IGNORED_GROUPS',
  [
    'counts',
    'plugins',
    'themes'
  ]
);
```

### `DOCKET_CACHE_LOG`

Set to `true` or `false` to enable or disable cache log.  
Default:
```php
define('DOCKET_CACHE_LOG', false);
```

### `DOCKET_CACHE_LOG_FILE`

Set the log file.  
Default:
```php
define('DOCKET_CACHE_LOG_FILE', WP_CONTENT_DIR.'/.object-cache.log');
```

### `DOCKET_CACHE_LOG_TIME`

Set log time format. Available options utc, local, wp.  
Default:
```php
define('DOCKET_CACHE_LOG_TIME', 'utc');
```

### `DOCKET_CACHE_LOG_FLUSH`

Set to `true` to empty the log file when the object cache is flushed.  
Default:
```php
define('DOCKET_CACHE_LOG_FLUSH', true);
```

### `DOCKET_CACHE_LOG_SIZE`

Set the maximum size of a log file in bytes.  
Default: 10MB. 1MB = 1048576 bytes  
```php
define('DOCKET_CACHE_LOG_SIZE', 10485760);
```

### `DOCKET_CACHE_GC`

The Docket Cache Garbage collector is scheduled to run every 30 minutes to clean empty files that are more than 2 minutes old. Set to false to disable the garbage collector.  
Default:
```php
define('DOCKET_CACHE_GC', true);
```

### `DOCKET_CACHE_ADVCPOST`

Set to `true` or `false` to enable or disable Advanced Post Cache features.  
Default:
```php
define('DOCKET_CACHE_ADVCPOST', true);
```

### `DOCKET_CACHE_MISC_TWEAKS`

Set to `true` or `false` to enable or disable miscellaneous WordPress performance tweaks.   
Default:
```php
define('DOCKET_CACHE_MISC_TWEAKS', true);
```

### `DOCKET_CACHE_PRELOAD`

Set to `true` or `false` to enable or disable cache preloading. If set to `true`, this plugin will fetch predefined URL related to admin page.  
Default:
```php
define('DOCKET_CACHE_PRELOAD', false);
```

### `DOCKET_CACHE_DISABLED`

Set to `true` to disable the object cache at runtime. No persistent cached objects at this time.  
Default:
```php
define('DOCKET_CACHE_DISABLED', false);
```
