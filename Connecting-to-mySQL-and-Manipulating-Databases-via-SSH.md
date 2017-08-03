## Connecting via Vagrant
1. First spin up the local instance:
 * `vagrant up`
2. SSH into the server:
 * `vagrant ssh`

## Connecting via MAMP
TODO

## Connecting via AWS
TODO

## Change a Password for a mySQL server:
1. First we’ll login to the MySQL server from the command line with the following command:
 * `mysql -u root -ppassword`
 * `mysql -u root -p`
 * **Note:** The above command will prompt the password ( *Secure* )
2. Now switch to the appropriate MySQL database with the following command:
 * `USE mysql;`
3. Next we’ll update the password for all MySQL users with the name root. Be sure to replace your_new_password with the actual new password:
 * `UPDATE user SET password=PASSWORD('your_new_password') WHERE User='root';`
4. Finally, reload the privileges:
 * `FLUSH PRIVILEGES;`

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
 * `USE [database];`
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
1. It only takes one simple command to delete a database in MySQL, but BEWARE; dropping a database can not be undone! The command is as follows:
 * `DROP DATABASE [database];`
2. If a database of the same name already exists, then you’ll receive this error:
 * `ERROR 1008 (HY000): Can't drop database '[database]'; database doesn't exist`
3. To avoid seeing this error, enter the following command:
 * `DROP DATABASE IF EXISTS [database];`

## Backup a mySQL Database
1. Create the dump and send the output into a file, like so:
 * `mysqldump [database] > [database].sql`
2. **Multiple** databases can be backed up at the same time:
 * `mysqldump --databases [database] [database] > [databases].sql`
3. Back up **all** of the databases on a server:
 * `mysqldump --all-databases > [all_databases].sql`
4. Since the dump files are just SQL commands, you can restore the database backup by telling mysql to run the commands in it and put the data into the proper database.
 * `mysql [database] < [database].sql`
5. If you are trying to restore a single database from dump of all the databases, you have to let mysql know like this:
 * `mysql --one-database [database] < [all_databases].sql`

`set global max_allowed_packet=64*1024*1024;`