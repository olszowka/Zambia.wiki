# Configuration

Configuration consists of two parts: db_name.php configuation file and configuration database tables.

## **db_name.php** configuation file

Make a copy of the file `webpages/db_name_sample.php`, put it in the parent directory of `webpages`, name it `db_name.php` and edit it as follows.

* **DBHOSTNAME**

    Set to machine name with mysql server.  Could be "localhost".

* **DBUSERID**

    Set to mysql user id of user with CRUD access to DB.  For best security, this user should not have permissions to edit schema.

* **DBPASSWORD**

    Password for user above.
