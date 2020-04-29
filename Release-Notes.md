Zambia does have formal releases (yet) so this page is organized by pull request (PR) starting with most recent.

## PR 58&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2020-04-23
### DB cleanup for upcoming Admin Phases change.
**Summary**

No visible functionality change; only preparatory work on DB Schema.

**Application Notes**

1. Apply the db patch script 49_phases.sql to your database.

<br/>

## PR 59&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2020-04-19
### Make ability for staff to edit user password configurable.
**Summary**

There is a new permission atom which controls which staff may edit user passwords.

**Application Notes**

1. Apply the db patch script 48_password_reset_optional.sql to your database.
1. Insert rows into the table Permissions to associate any UserRoles you want with permatomid 18 so those users may edit passwords.


<br/>

## PR 57&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2020-04-19
### Clean up various bugs.
**Summary**

1. Make various brainstorm views of sessions compatible with recent change to display tags in more places.
1. Fix problem where _Notes for Program Staff_ on Assign Participants page wasn't saving.
1. Small changes to remove deprecated PHP syntax.

**Application Notes**

None.

<br/>

## PR 56&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2020-04-13
### Refactor XSL Transformations.
**Summary**

This change is entirely a refactoring of the code to make it more maintainable.  There is no functional change.

**Application Notes**

None.

<br/>

## PR 55&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2020-04-13
### Refactor header rendering code.
**Summary**

1. This change is primarily a refactoring of the code to make it more maintainable.
1. All code to handle window resizing has been removed and replaced with use of flexbox styling. Therefore Zambia no longer supports IE browser < version 11.

**Application Notes**

None.

<br/>

## PR 54&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2020-04-05
### Fix bug with title searches.
**Summary**

In several places where the user could search sessions on session title, the title constraint was not actually applied to the query.  This bug has been fixed.

**Application Notes**

None.

<br/>

## PR 53&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2020-03-30
### Code cleanup.
**Summary**

This change is entirely a refactoring of the code to make it more maintainable.  There is no functional change. Some unused files were deleted.

**Application Notes**

None.

<br/>

## PR 51&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2020-03-15
### Miscellaneous bug fixes.
**Summary**

The most significant change cleans up syntax of some mySQL queries to avoid errors on newer versions.

**Application Notes**

None.
