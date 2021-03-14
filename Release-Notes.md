Zambia does not have formal releases (yet) so release notes are organized by PR.  This page contains all release notes from 2021.  Also see [older release notes](https://github.com/olszowka/Zambia/wiki/Release-Notes-2019–2020).

## PR 95&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2021-03-14
### More bug fixes for PR 93.
**Summary**

Fixes problems with retrieving and editing sessions from [PR 93](#pr-932021-01-17)

**Application Notes**

None.

## PR 94&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2021-01-18
### Bug fixes for PR 93.
**Summary**

Fixes problems with db creation scripts and one of the js files from [PR 93](#pr-932021-01-17)

**Application Notes**

None.

## PR 93&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2021-01-17
### Editing of more user data.
**Summary**

When Zambia does not get user data from an integration with a registration system, users can be created and edited directly from Zambia. User permission roles may also be edited.

**Application Notes**

1. Starting with this PR, the minimum version of PHP is 7.1.  Upgrade your PHP instance if necessary.
1. Add an entry for "USE_REG_SYSTEM" in your `db_name.php` configuration file.
1. If you are not integrating with a registration system, add an entry for "REG_PART_PREFIX" in your `db_name.php` configuration file.
1. Apply the db patch script `57_create_user_permission.sql` to your database.  Note, if you have non-standard permission/role configuration, you might need to tweak that script.
1. If you are integrating with a registration system, ensure the text on the My Profile page aligns with your convention's details by using the "Edit Custom Text" page to edit the "My Profile" text.
1. There are two new `PermissionAtoms`: `CreateUser` and `EditUserPermRoles`.  Ensure these are assigned to `PermissionRoles` to fit your needs.  Note, if a user has permission to `CreateUser`, but not `EditUserPermRoles`, the users so created will not be able to log in. See this page with more details on the [EditUserPermRoles](https://github.com/olszowka/Zambia/wiki/EditUserPermRoles-permission-atom) atom.
1. This PR has bugs with db creation scripts and the Admin Participants page.  It is fixed by [PR 94](#pr-942021-01-18).
1. This PR has bugs with editing Sessions which fix are not merged into master.  It is fixed by [PR 95](#pr-952021-03-14).

<br/>

