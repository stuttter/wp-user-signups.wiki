# Developer API

## Retrieve one signup

```php
$signup = get_signup( $signup_id );

if ( $signup ) {
    echo esc_html( $signup->user_email );
}
```

`get_signup()` accepts an ID, database-like object, or `WP_Signup`. The object
uses read-only-style magic properties backed by its internal data object.

You can also use `WP_Signup::get_instance( $signup_id )` directly.

## Create a signup

```php
$signup = WP_Signup::create(
    array(
        'user_login' => 'new-member',
        'user_email' => 'new-member@example.test',
        'meta'       => array( 'source' => 'registration-form' ),
    )
);

if ( is_wp_error( $signup ) ) {
    // Handle validation, duplicate, or database failure.
}
```

Creation validates the supported fields, inserts the record, clears and primes
its cache, fires `wp_signups_created`, and triggers the signup notification.

Supported record fields are `domain`, `path`, `title`, `user_login`,
`user_email`, `registered`, `activated`, `active`, `activation_key`, and `meta`.

## Update a signup

```php
$result = $signup->update(
    array(
        'user_email' => 'corrected@example.test',
    )
);
```

Returns `true` after an update or `WP_Error` after a database failure. The
method validates fields, refreshes the object, clears caches, and fires
`wp_signups_updated` with both new and previous objects.

## Activate a signup

```php
$result = $signup->activate();

if ( is_wp_error( $result ) ) {
    // The username/email may exist, or account/site creation may have failed.
}
```

Activation creates a user and may create a multisite site. On success, the
returned array includes `user_id`, generated `password`, and `meta`; site
signups also include `blog_id` and `title`. Never log or display the returned
password.

## Resend a notification

```php
$signup->notify();
```

This fires `after_signup_user` or `after_signup_site`. It relies on WordPress or
another hooked integration to send the actual message.

## Delete a signup

```php
$result = $signup->delete();
```

Deletion is permanent. The method removes the signup, clears its cache, and
fires `wp_signups_deleted`.

## Signup metadata

The metadata API follows WordPress's standard metadata signatures:

```php
add_signup_meta( $signup_id, 'source', 'invite' );
$source = get_signup_meta( $signup_id, 'source', true );
update_signup_meta( $signup_id, 'source', 'admin' );
delete_signup_meta( $signup_id, 'source' );
```

`update_signupmeta_cache( $ids )` primes metadata for a list of signup IDs.

## Cache helpers

- `_prime_signup_caches( $ids, $update_meta_cache )`
- `update_signup_cache( $signups, $update_meta_cache )`
- `clean_signup_cache( $signup )`

Prefer the object methods for writes because they perform the necessary cache
maintenance automatically.
