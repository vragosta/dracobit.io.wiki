## Create a mySQL User
1. We’ll create a user with the name testuser , and the password test123test!.
 * `CREATE USER 'testuser'@'localhost' IDENTIFIED BY 'test123test!';`
2. Viewing a full list of MySQL users, including the host they’re associated with, can be done with the following select statement:
 * `SELECT User,Host FROM mysql.user;`

## Remove a mySQL User
TODO

## Grant Permissions for a mySQL User
1. The basic syntax for granting permissions is as follows:
 * `GRANT permission ON database.table TO 'user'@'localhost';`
2. Here is a short list of commonly used permissions:
 * **ALL** - Allow complete access to a specific database. If a database is not specified, then allow complete access to the entirety of MySQL.
 * **CREATE** - Allow a user to create databases and tables.
 * **DELETE** - Allow a user to delete rows from a table.
 * **DROP** - Allow a user to drop databases and tables.
 * **EXECUTE** - Allow a user to execute stored routines.
 * **GRANT OPTION** - Allow a user to grant or remove another user's priveleges.
 * **INSERT** - Allow a user to insert rows from a table.
 * **SELECT** - Allow a user to select data from a database.
 * **SHOW DATABASES** - Allow a user to view a list of all databases.
 * **UPDATE** - Allow a user to update rows in a table.  

 **Example#1:** To grant CREATE permissions for all databases * and all tables * to the user we created in the previous tutorial, testuser , use the following command:
 * `GRANT CREATE ON *.* TO 'testuser'@'localhost';`  

 Using an asterisk (*) in the place of the database or table is a completely valid option, and implies all databases or all tables. 
 
 **Example#2:** To grant testuser the ability to drop tables in the specific database, tutorial_database , use the DROP permission:
 * `GRANT DROP ON tutorial_database.* TO 'testuser'@'localhost';`  

3. When finished making your permission changes, it’s good practice to reload all the privileges with the flush command:
 * `FLUSH PRIVELEGES;`

4. After you’ve granted permissions to a MySQL user you’ll probably want to double check them. Use the following command to check the grants for testuser:
 * `SHOW GRANTS FOR 'testuser'@'localhost';`

## Remove Permissions for a mySQL User
TODO

## Granting A User Admin Privileges for WordPress through mySQL Command
`UPDATEwp_usermetaSETmeta_value='a:1:{s:13:"administrator";b:1;}' WHEREuser_id='100190' ANDmeta_key`='wp_capabilities'`