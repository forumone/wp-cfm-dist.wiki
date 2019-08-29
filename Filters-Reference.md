### `wpcfm_configuration_items`
Registers custom settings to track with WP-CFM. New registered configuration items will display at the bottom of the bundle window expanded.
```php
/**
 * @param array $items Associative array of configuration items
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
 * $params['name']          The option name
 * $params['group']         The option group
 * $params['old_value']     The current DB value that will get overwritten
 * $params['new_value']     The new DB value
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
 * @param string $format The default 'json' format.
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
 * @return array
 */
function enable_multi_env() {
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
 * @return string
 */
function set_current_env() {
    // Detect with your own code logic the current environment the WordPress site is running.
    // Generally this will be defined in a constant inside `$_ENV` or `$_SERVER` super-globals.
    // ...

    $current_env = 'dev';

    return $current_env;
}
add_filter( 'wpcfm_current_env', 'set_current_env' );
```

> On [Pantheon](https://pantheon.io) hosting the current running environment name will be automatically detected by reading the `PANTHEON_ENVIRONMENT` constant. This filter can also be used to override/modify this value.

***