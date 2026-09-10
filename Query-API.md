# Query API

`WP_Signup_Query` provides a `WP_Query`-style interface for signup records.

```php
$query = new WP_Signup_Query(
    array(
        'active'   => 0,
        'number'   => 20,
        'orderby'  => 'registered',
        'order'    => 'DESC',
    )
);

foreach ( $query->signups as $signup ) {
    echo esc_html( $signup->user_email );
}
```

You may also instantiate an empty query and call `$query->query( $args )`.

## Identification and inclusion

- `ID`
- `signup__in`
- `signup__not_in`

## User and site fields

- `domain`, `domain__in`, `domain__not_in`
- `path`, `path__in`, `path__not_in`
- `title`
- `user_login`, `user_login__in`, `user_login__not_in`
- `user_email`, `user_email__in`, `user_email__not_in`
- `active`
- `key`, `key__in`, `key__not_in`

## Search

Use `search` with optional `search_columns`. Supported searchable columns are
the signup login and email fields. The `signup_search_columns` filter can adjust
the selected columns.

## Date and metadata queries

- `registered_query` accepts `WP_Date_Query` clauses for registration time.
- `activated_query` accepts `WP_Date_Query` clauses for activation time.
- `meta_query` accepts `WP_Meta_Query` clauses for signup metadata.

## Pagination and output

- `number` limits rows; the default is 100.
- `offset` skips rows.
- `orderby` defaults to `signup_id` and supports signup ID, registration,
  activation, domain length, path length, login, and email keys.
- `order` accepts `ASC` or `DESC`.
- `fields => 'ids'` returns IDs instead of objects.
- `count => true` returns a count.
- `no_found_rows => false` populates `found_signups` and `max_num_pages`.

## Caching

`update_signup_cache` and `update_signup_meta_cache` control whether result and
metadata caches are primed. Both default to `true` in the current implementation.
