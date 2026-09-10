# Hooks and Filters

## Object lifecycle actions

- `wp_signups_created( WP_Signup $signup )` runs after insertion and before the
  initial notification.
- `wp_signups_updated( WP_Signup $signup, WP_Signup $old_signup )` runs after a
  successful update.
- `wp_signups_deleted( WP_Signup $signup )` runs after deletion.
- `clean_signup_cache( int $signup_id, WP_Signup $signup )` runs after object
  and metadata caches are cleared.

## WordPress activation and notification actions

- `after_signup_user( $user_login, $user_email, $activation_key, $meta )`
- `after_signup_site( $domain, $path, $title, $user_login, $user_email, $activation_key, $meta )`
- `wpmu_activate_user( $user_id, $password, $meta )`
- `wpmu_activate_blog( $blog_id, $user_id, $password, $title, $meta )`

WP User Signups deliberately uses these established actions for compatibility
with WordPress's notification and multisite activation ecosystem.

## General filters

- `get_signup` filters a retrieved `WP_Signup` object.
- `wp_signups_admin_url` filters generated administration URLs.
- `wp_signups_get_statuses` filters the Pending and Activated views.
- `wp_signups_is_multisite` controls whether multisite-specific UI is exposed.
- `wp_signups_map_meta_cap` filters resolved signup capabilities.
- `wp_signups_sanitize_signup_ids` filters requested signup IDs.

## List-table and query filters

- `wp_signups_bulk_actions` filters signup bulk actions.
- `wp_signups_bulk_messages` filters administration result messages.
- `signups_bulk_action-{$action}` handles an additional bulk action. It receives
  selected IDs, the processed-ID array by reference, and the action name.
- `signup_search_columns` filters fields used for a search.
- `found_signups_query` filters the SQL used to count found rows.

When extending bulk behavior, check capabilities and nonces, validate every
ID, and append only successful records to the processed array.
