# Orbis Twitter

> [!WARNING]
> **Deprecated.** This plugin is no longer maintained and can be deactivated and removed.

Twitter no longer exists (it is now X), and the embedded Twitter timelines this plugin was built for stopped working long ago: the widget IDs (`data-widget-id`) these timelines relied on were retired by Twitter years ago.

## What it did

The plugin only added a "Twitter" section to the Orbis settings page, with these options:

- `orbis_twitter_widget_id`
- `orbis_twitter_consumer_key`
- `orbis_twitter_consumer_secret`
- `orbis_twitter_access_token`
- `orbis_twitter_access_token_secret`

The plugin itself never used these options. Only the `orbis_twitter_widget_id` option was read by the Orbis theme's `templates/company_twitter.php` and `templates/person_twitter.php` templates, to show a timeline on company and person pages. The API credentials were never used.

## Removing

1. Deactivate and delete the plugin.
2. Optionally remove the options it left behind:

   ```sh
   wp option delete orbis_twitter_widget_id orbis_twitter_consumer_key orbis_twitter_consumer_secret orbis_twitter_access_token orbis_twitter_access_token_secret
   ```
