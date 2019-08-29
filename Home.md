# Core Architecture

The following are the basic types of Configuration:

### Item
A basic unit of Configuration that can be exported and imported. 

Generally this would be an `option_name`/`option_value` pair from the `wp_options` table. This could also be different on custom config integrations, (e.g. a plugin that uses it's own custom table to store his settings).

![Configuration item screenshot](https://i.imgur.com/7puxfNc.png)

### Bundle
A set of Configuration Items with a logical grouping

![Configuration bundle screenshot](https://i.imgur.com/lmAyj8D.png)

### Provider
A Wordpress plugin or [custom class](https://github.com/forumone/wp-cfm/tree/master/includes/integrations) that provides the actual list, import and export functionality for Configuration Items.

#### Built-in configuration providers
* [WPCFM_Advanced_Custom_Fields](https://github.com/forumone/wp-cfm/blob/master/includes/integrations/acf.php)
* [WPCFM_Custom_Field_Suite](https://github.com/forumone/wp-cfm/blob/master/includes/integrations/custom-field-suite.php)
* [WPCFM_Taxonomy](https://github.com/forumone/wp-cfm/blob/master/includes/integrations/taxonomy.php)

_See these :point_up: custom provider classes as an example to create your own._