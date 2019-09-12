To track different configurations for different environments, the filters [`wpcfm_multi_env`](https://github.com/forumone/wp-cfm/wiki/Filters-Reference#wpcfm_multi_env) and [`wpcfm_current_env`](https://github.com/forumone/wp-cfm/wiki/Filters-Reference#wpcfm_current_env) must be set in a [mu-plugin](https://wordpress.org/support/article/must-use-plugins/). Since they alter the default configuration of WP-CFM when it is initialized, they must be defined in a mu-plugin and registered before the plugin is loaded. 

We recommend adding a file like `wp-cfm-multi-env.php` inside `wp-content/mu-plugins/` just for this purpose.

> wp-content/mu-plugins/wp-cfm-multi-env.php

```php
<?php
/*
Plugin Name: WP-CFM Multi-environment 
Description: Enables configuration management for multiple environments.
*/

// If this file is called directly, abort.
if ( ! defined( 'WPINC' ) ) {
	die;
}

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
