# Managing Signups

## The signup list

The default view shows pending signups. Each row contains the requested user,
activation key, registration time, and activation time. Hover over a row for
the actions allowed by the current account.

![Pending signup with row and bulk actions](images/signups-list.jpg)

### Available actions

- **Edit** changes the stored request.
- **Resend** triggers the normal user or site-signup notification action.
- **Activate** creates the user and, when applicable, the requested site.
- **Delete** permanently removes the signup record.

The same operations are available in the bulk-action menu for selected rows.
Activation and deletion affect real account data, so verify the selected rows
before applying a bulk action.

## Add a signup

Select **Add New**. User Login and User Email are required. Registration time
and activation key are generated when left blank.

![Add New Signup screen](images/add-signup.jpg)

On multisite, the form also includes Domain, Path, and Title. Leave the site
fields empty for an account-only signup.

Creating a signup triggers its notification immediately.

## Edit a signup

Edit exposes the normalized database values, including timestamps, status, and
activation key.

![Edit Signup screen](images/edit-signup.jpg)

- Pending records use `0000-00-00 00:00:00` for the activation timestamp.
- Leaving the activation key blank generates a replacement key.
- Changing Status to Activated updates the record; using the **Activate** row
  action is what performs user and optional site creation.
- Serialized request details appear as Meta on multisite. Change them only when
  you understand the activation workflow that consumes them.

## Search, sort, and page size

Use the search box for login or email values. Column headings sort supported
fields. **Screen Options** controls the number of signups shown per page.
