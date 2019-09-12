WP-CFM supports [pull / push / diff] of bundles from the command-line using [WP-CLI](https://wp-cli.org):

```
wp config pull [bundle_name]
wp config push [bundle_name]
wp config diff [bundle_name]
wp config bundles
wp config show_bundle [bundle_name]
```

You can optionally set `bundle_name` to `all` to include all bundles.

Append the `--network` flag to include multisite bundles.