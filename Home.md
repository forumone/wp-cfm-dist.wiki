# Core Architecture

The following are the basic types of Configuration:

### Item
A basic unit of Configuration that can be exported and imported. 

Generally this would be an `option_name`/`option_value` pair from the `wp_options` table. This could also be different on custom config integrations, (e.g. a plugin that uses it's own custom table to store his settings).

![Configuration item screenshot](https://github.com/user-attachments/assets/c8f9584c-1205-4a2b-914a-dc4bc0547a80)

### Bundle
A set of Configuration Items with a logical grouping

![Configuration bundle screenshot](https://github.com/user-attachments/assets/5b965f90-4de0-42ef-b298-e0a03215d3f6)

### Provider
A WordPress plugin or [custom class](https://github.com/forumone/wp-cfm-dist/tree/main/includes/integrations) that provides the actual list, import and export functionality for Configuration Items.

#### Built-in configuration providers
* [WPCFM_Advanced_Custom_Fields](https://github.com/forumone/wp-cfm-dist/blob/main/includes/integrations/acf.php)
* [WPCFM_Custom_Field_Suite](https://github.com/forumone/wp-cfm-dist/blob/main/includes/integrations/custom-field-suite.php)
* [WPCFM_Taxonomy](https://github.com/forumone/wp-cfm-dist/blob/main/includes/integrations/taxonomy.php)

_See these :point_up: custom provider classes as an example to create your own._