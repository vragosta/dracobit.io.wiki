1. Download [MAMP](http://downloads4.mamp.info/MAMP-PRO/releases/3.5/MAMP_MAMP_PRO_3.5.pkg) and follow the installation instructions. [Make sure it goes into your Applications folder.]
2. Download [Wordpress 4.4.2](https://wordpress.org/wordpress-4.4.2.zip).
3. Unzip ***wordpress-4.4.2.zip*** and put its contents onto the desktop. [The name of the folder should be ***wordpress***].
4. Create a folder named ***localenv*** on your Desktop.
5. Drag the ***wordpress*** folder into the newly created ***localenv*** folder.
6. Rename the ***wordpress*** folder to ***dracobit.io***.
7. Open the ***dracobit.io*** folder and rename the ***wp-content*** folder to ***_master***.
8. We need to create a new wp-content folder with the contents from the dracobit repository. To do so open terminal and navigate to dracobit.io with the command:  
  `cd ~/Desktop/localenv/dracobit.io`.
9. Then run the command: ( Reference: [Dracobit Repository](https://github.com/vragosta/dracobit.io) )  
  `git clone https://github.com/vragosta/dracobit.io.git wp-content`.
10. Open ***MAMP***, and click ***Open Webstart Page***.
11. Click ***Tools***, followed by ***phpMyAdmin***.
12. On the left hand column of ***phpMyAdmin***, click ***New***.
13. Create a database called ***dracobit***. ( Do **not** change collation ).
14. Open terminal and if you are not already in the ***dracobit.io*** directory, run the command:  
  `cd ~/Desktop/localenv/dracobit.io`.
15. Open the ***wp-config-sample.php*** file in Atom with the command:  
  `atom wp-config-sample.php`
16. Change the following lines:  
  `define('DB_NAME', 'database_name_here')` => `define('DB_NAME', 'dracobit')`  
  `define('DB_USER', 'username_here')` => `define('DB_USER', 'root')`  
  `define('DB_PASSWORD', 'password_here')` => `define('DB_PASSWORD', 'root')`
17. Save the file, and the rename it from ***wp-config-sample.php*** to ***wp-config.php***.