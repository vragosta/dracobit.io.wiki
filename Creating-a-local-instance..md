1. Download [MAMP](http://downloads4.mamp.info/MAMP-PRO/releases/3.5/MAMP_MAMP_PRO_3.5.pkg) and follow the installation instructions. [Make sure it goes into your Applications folder.]
1. Download [Wordpress 4.4.2](https://wordpress.org/wordpress-4.4.2.zip).
2. Unzip ***wordpress-4.4.2.zip*** and put its contents onto the desktop. [The name of the folder should be ***wordpress***].
3. Create a folder named ***localenv*** on your Desktop.
4. Drag the ***wordpress*** folder into the newly created ***localenv*** folder.
5. Rename the ***wordpress*** folder to ***dracobit.io***.
6. Open the ***dracobit.io*** folder and rename the ***wp-content*** folder to ***_master***.
7. We need to create a new wp-content folder with the contents from the dracobit repository. To do so open terminal and navigate to dracobit.io with the command:  
  `cd ~/Desktop/localenv/dracobit.io`.
8. Then run the command: ( Reference: [Dracobit Repository](https://github.com/vragosta/dracobit.io) )  
  `git clone https://github.com/vragosta/dracobit.io.git wp-content`.
9. Open ***MAMP***, and click ***Open Webstart Page***.
10. Click ***Tools***, followed by ***phpMyAdmin***.
11. On the left hand column of ***phpMyAdmin***, click ***New***.
12. Create a database called ***dracobit***. ( Do **not** change collation ).