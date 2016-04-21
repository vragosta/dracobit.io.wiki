## Connecting via Vagrant
1. Connecting and SSH-ing into the server:
 * `vagrant up`
 * `vagrant ssh`

## Connecting via MAMP
TODO

## Connecting via AWS
TODO

## Display mySQL Database
1. Run the following command and you will see the list of all databases without logging into your mySQL server:
 * `mysqlshow -u root`
2. Show tables in a particular database without logging into your mySQL server:
 * `mysqlshow -u root [databasename]`
3. Log in as root to your MySQL server, using the following command:
 * `mysql -u root`
4. After a successful login you will be in MySQL shell. Run the following command at the shell prompt:
 * `SHOW DATABASES;`

## Select a mySQL Database
1. When executing commands via the MySQL command line, a database may be explicitly specified. However, by default all MySQL operations run via the command line are performed on the currently selected database. Which database is currently selected? To find out issue the following command:
 * `SELECT database();`
 * **Note:** The result is *null*, meaning a database is not currently selected.
2. To select a database for use with subsequent MySQL operations, use the following command:
 * `USE [database]`
 * **Note:** That command should yield a result of *Database changed*.
3. To verify the database has been selected simply issue the following command (which we ran previously):
 * `SELECT database();`

## Create a mySQL Database
1. To create a database type the following command:
 * `CREATE DATABASE [database];`
2. If a database of the same name already exists, then a new database will not be created and you’ll receive this error:
 * `ERROR 1007 (HY000): Can't create database '[database]'; database exists`
3. To avoid seeing this error, enter the following command:
 * `CREATE DATABASE IF NOT EXISTS [database];`

## Delete a mySQL Database
1. 