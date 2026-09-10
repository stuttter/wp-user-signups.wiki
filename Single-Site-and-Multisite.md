# Single-Site and Multisite

WP User Signups intentionally supports single-site, multisite, and
multi-network installations while preserving WordPress's familiar activation
actions.

## Single-site

- Signup management appears in the ordinary administration menu.
- Management capabilities map to `manage_options`.
- Activation creates a WordPress user with `wp_create_user()`.
- Site-specific fields are hidden.

## Multisite

- Signup management appears in Network Admin.
- Account-only activation uses `wpmu_create_user()`.
- A signup with Domain and Path may also create a site with
  `wpmu_create_blog()`.
- The plugin fires WordPress's established `wpmu_activate_user` and
  `wpmu_activate_blog` actions after successful activation.

## Notifications

Resending does not implement a separate mailer. It fires `after_signup_user` or
`after_signup_site`, allowing WordPress and compatible plugins to deliver the
normal activation message.

## Multi-network and shared user tables

`wp_signups_is_multisite` is filterable for installations that share global
user and signup tables across unusual network arrangements. Treat changes to
this behavior as infrastructure work and test them against the complete network
topology.
