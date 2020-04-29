Zambia does have formal releases (yet) so this page is organized by pull request (PR) starting with most recent.

## PR 59
### Make ability for staff to edit user password configurable.
**Summary**

There is a new permission atom which controls which staff may edit user passwords.

**Application Notes**

1. Apply the db patch script 48_password_reset_optional.sql to your database.
1. Insert rows into the table Permissions to associate any UserRoles you want with permatomid 18 so those users may edit passwords.

## PR 58
### DB cleanup for upcoming Admin Phases change.
**Summary**

No visible functionality change; only preparatory work on DB Schema.

**Application Notes**

1. Apply the db patch script 49_phases.sql to your database.
