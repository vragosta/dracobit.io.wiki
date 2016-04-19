## Getting started with MAMP

1. Create a new folder in a desired location (This is crucial because your document root will point to this folder). For example, I created an "instances" folder on my desktop, and within this folder I have a folder for "sc.org", "sc.me", etc. 

2. In this new folder, port over a clean Wordpress install and replace files accordingly. You can also just copy and paste the entire repo into this new folder if you have access to those files. 

3. Start up the servers in MAMP, and Open WebStart page if it doesn't automatically do so. On this page, go to Tools -> phpMyAdmin. 

4. On the left panel, click "New" and create a new database. This name **MUST** be identical to the name of the folder where WP files live. Collation -> latin1_swedish_ci (for consistencies sake). 

5. Now we must generate a database dump of the database we are looking to replicate. If you don't have immediate access to the .sql file, use this command to generate it: `/Applications/MAMP/Library/bin/mysqldump -u root -proot sc_me > ~/Desktop/sc_me.sql` (**Change accordingly**)

  **Getting .sql files from Vagrant**  

  `mysqldump -u root [database name] > ~/var/www/html/database.sql`

6. Once we get our hands on a database dump, we need to import it in our newly created database. In phpMyAdmin, find the import tab on the top. If the .sql file is small enough, simply "Choose File" and "Go". If it is too large, use this command to import: `/Applications/MAMP/Library/bin/mysql -u root -proot sc_me < ~/Desktop/scme_new.sql` (**Change accordingly**)

7. If imported successfully, you should see the database populate on the right panel. You are almost there! This step is crucial. It is time to configure the wp-config.php file to match with your database. Add the following 2 lines to the top of the file (with YOUR IP Address):

* `define('WP_SITEURL', 'http://192.168.1.3:8888');`
* `define('WP_HOME', 'http://192.168.1.3:8888');` 

Change the DB_NAME, USER, and PASSWORD accordingly and update [WordPress Authentication Keys and Salts](https://api.wordpress.org/secret-key/1.1/salt/). Enter the SITEURL into your browser and you should see your local instance successfully populate. 


***

[How to Add an Admin User to the WordPress Database via MySQL](http://www.wpbeginner.com/wp-tutorials/how-to-add-an-admin-user-to-the-wordpress-database-via-mysql/)