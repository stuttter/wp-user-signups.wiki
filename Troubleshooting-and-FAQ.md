# Troubleshooting and FAQ

## Where is the signup screen?

On single-site WordPress, look for **Sign ups** in the main administration menu.
On multisite, open Network Admin. Confirm that the plugin is network-activated
where appropriate and that the current account has `manage_signups`.

## Resend completed but no email arrived

Resend fires WordPress's `after_signup_user` or `after_signup_site` action. Mail
delivery still depends on the callbacks attached to that action and the site's
mail configuration. Check mail logs or an SMTP plugin, and confirm that no
integration removed the normal notification callback.

## Activation says the username or email is already in use

The signup cannot create a second account with an existing login or email.
Determine whether the existing account is the intended person before deleting
or changing the pending signup.

## Does changing Status to Activated create a user?

No. Editing changes the signup record. Use the **Activate** row or bulk action
to run the complete user and optional site creation workflow.

## Does the plugin work on single-site WordPress?

Yes. It provides the signup tables and maps management permissions to
`manage_options`.

## Does it work with BuddyPress, bbPress, and GlotPress?

The plugin is designed to preserve WordPress's established signup and
activation actions used by compatible integrations. Test the exact combination
of plugins and registration flow before deploying changes to a production site.

## Where should support requests go?

- Usage questions: [WordPress.org support](https://wordpress.org/support/plugin/wp-user-signups/)
- Design and development: [GitHub Discussions](https://github.com/stuttter/wp-user-signups/discussions)
- Reproducible bugs: [GitHub Issues](https://github.com/stuttter/wp-user-signups/issues)
