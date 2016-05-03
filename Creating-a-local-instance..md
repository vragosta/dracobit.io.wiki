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
18. Download the [dracobit.sql](https://drive.google.com/file/d/0BzJIUjkO7cOJQ2d3QkxzNlNFdjA/view?usp=sharing) file and put it on your ***Desktop***.
19. In terminal, run the following command:  
  `/Applications/MAMP/Library/bin/mysql -u root -proot dracobit < ~/Desktop/dracobit.sql`
20. Confirm the database is now populated by checking ***phpMyAdmin***, and selecting ***dracobit***. For example, you should see tables with the names ***wp_users***, ***wp_posts***, ***wp_******etc.
21. Back in terminal, run the command:  
  `ifconfig`
22. Check ***eth0->inet ip address***, and write it down for we will need it in the next step. For example, 192.168.1.*155*.
23. Reopen the ***wp-config.php*** file and at the top under the ***<?php*** tag, enter the following information:  
  `define('WP_SITEURL', your_ip_address);`  
  `define('WP_HOME', your_ip_address);`
24. In ***MAMP***, select the ***preferences*** button and click ***ports***.
25. Change ***Apache Port*** to ***80***, and ***MySQL Port*** to ***3306*** respectively.
26. Return to the ***MAMP*** home screen, and select ***start servers*** and await the ***Apache Server*** and ***MySQL Server*** boxes to change to a green color.
27. Open a new tab in your browser, and enter your ***ip address***. For example, ***192.168.1.155***.
28. Congratulations, if completed successfully the dracobit.io homepage should appear!