### `wpcfm_configuration_items`
Registers custom settings to track with WP-CFM. New registered configuration items will display at the bottom of the bundle window expanded.
```php
/**
 * @param array $items - Associative array of configuration items
 * @return array
 */
function my_configuration_items( $items ) {

    // Code here to obtain your custom configuration data.
    // ...

    $items['myprefix_data'] = [
        'value'     => 'YOUR CONFIGURATION DATA',
        'label'     => 'The value label', // optional
        'group'     => 'The Group Name', // optional
    ];
    return $items;
}
add_filter( 'wpcfm_configuration_items', 'my_configuration_items' );
```

***


### `wpcfm_pull_callback`

Tells WP-CFM how to import custom settings to the WordPress database.

```php
/**
 * @param string $params['name']       - The option name
 * @param string $params['group']      - The option group
 * @param mixed $params['old_value']   - The current DB value that will get overwritten
 * @param mixed $params['new_value']   - The new DB value
 */
function my_pull_callback( $params ) {
    if ( 'myprefix_data' == $params['name'] ) {
        // Import the data
    }
}
add_filter( 'wpcfm_pull_callback', 'my_pull_callback' );
```

***


### `wpcfm_config_format`

Allows changing WP-CFM configuration files to a different format, e.g. YAML instead of JSON.

```php
/**
 * @param string $format - Default is 'json' format.
 * @return string
 */
function use_yaml_config_format( $format ) {
    $format = 'yaml';   // Value can be 'yaml' or 'yml'.
    return $format;
}
add_filter( 'wpcfm_config_format', 'use_yaml_config_format' );
```

***


### `wpcfm_multi_env`

Allows to activate and register multiple environments to manage different configurations. Works in conjunction with [`wpcfm_current_env`](https://github.com/forumone/wp-cfm/wiki/Filters-Reference#wpcfm_current_env). Check with your hosting what are the environment names they use.


```php
/**
 * @param array $environments - Default is an empty array [] meaning multi environment config is disabled.
 * @return array 
 */
function enable_multi_env( $environments ) {
    // Define an array containing the hosting environment names. 
    // Or detect these with your own code logic if all are available in `$_ENV` or `$_SERVER` super-globals. 
    // ...

    $environments = [
        'dev',
        'stage',
        'prod'
    ];

    return $environments;
}
add_filter( 'wpcfm_multi_env', 'enable_multi_env' );
```

> The WP-CFM plugin detects and registers [Pantheon environment](https://pantheon.io/docs/read-environment-config) names (`dev`, `test`, `live`) out of the box when is running on [Pantheon](https://pantheon.io) hosting. This filter can also be used to override/modify the automatically detected Pantheon environments.

***


### `wpcfm_current_env`

Defines the current environment the WordPress site is running when [`wpcfm_multi_env`](https://github.com/forumone/wp-cfm/wiki/Filters-Reference#wpcfm_multi_env) enables the multi environment feature.


```php
/**
 * @param string $env - Default is an empty string ''.
 * @return string 
 */
function set_current_env( $env ) {
    // Detect with your own code logic the current environment the WordPress site is running.
    // Generally this will be defined in a constant inside `$_ENV` or `$_SERVER` super-globals.
    // ...

    $env = 'dev';

    return $env;
}
add_filter( 'wpcfm_current_env', 'set_current_env' );
```

> On [Pantheon](https://pantheon.io) hosting the current running environment name will be automatically detected by reading the `PANTHEON_ENVIRONMENT` constant. This filter can also be used to override/modify this value.

***


### `wpcfm_is_ssot`

Sets WP-CFM bundle's config files as the [Single Source of Truth (SSOT)](https://en.wikipedia.org/wiki/Single_source_of_truth). Making this filter return `true` will skip loading from the WordPress database the tracked plugin options on WP-CFM. Then instead it will read and apply them directly from the bundle's configuration files in the filesystem.


```php
/**
 * @param bool $is_ssot - Default is false
 * @return bool
 */
add_filter( 'wpcfm_is_ssot', '__return_true' );
```

> Uses [`pre_option_{$option}`](https://developer.wordpress.org/reference/hooks/pre_option_option/) filter.

***


### `wpcfm_config_use_yaml_diff`

Allows to disable the YAML format style in the Diff Viewer. If disabled, array values will be shown as a plain serialized array string, same how they are saved into the database.


```php
/**
 * @param bool $use_yaml_diff - Default is true
 * @return bool
 */
add_filter( 'wpcfm_config_use_yaml_diff', '__return_false' );
```


***


### `wpcfm_config_dir`

Allows to filter the server path of the directory that contains the WP-CFM bundle's config files.


```php
/**
 * @param string $config_dir - Default is "<root>/wp-content/config"
 * @return string
 */
function change_config_dir( $config_dir ) {
    // Change default path to $config_dir
    // ...

    $config_dir = $_SERVER['DOCUMENT_ROOT'] . '/private/config';

    return $config_dir;
}
add_filter( 'wpcfm_config_dir', 'change_config_dir' );
```


***


### `wpcfm_config_url`

Allows to filter the URL to the directory that contains the WP-CFM bundle's config files.


```php
/**
 * @param string $config_url - Default is "<domain>/wp-content/config"
 * @return string
 */
function change_config_url( $config_url ) {
    // Change default URL to $config_url
    // ...

    $config_url = WP_HOME . '/private/config';

    return $config_url;
}
add_filter( 'wpcfm_config_url', 'change_config_url' );
```
