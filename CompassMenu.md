* Open a database connection
  * Based on the information in the user's session file (stored in the users .config directory, log into the database with cXXXXXX as the username, where XXXXXX is the user's employee ID
  * 
* Look up menu items that user has access to in the database
* Look up the code necessary to run the menu items, found in code_path/etc/menu/menu_cmds.cfg
* Attach the code to each menu item
* Create Menu UI with four sections, Money, People, Items, and Favorites
* Add drop down menus with the following options:
  * File
    * Show Notifications
    * Exit
  * Favorites
    * Add to Favorites
    * Delete from Favorites
  * Help
    * About
  * Fiscal Year
* Add menu items to the first three sections, based on the category id
* Look up favorites in favorites.txt, stored in user's config path
* Check to see if user has access to the Notification Widget.
  * If yes, see if any notifications are pending (table notifications, person_id is user's person_id, and not closed).
    * If there are pending notifications, load the Notification Widget.
* Wait for input
  * When user clicks on a menu item, run the code for that module (found above)
  * If user clicks File/Open Notifications, open the Notification Widget
  * If user clicks File/Exit, close the Menu and all child windows
  * If user clicks Favorites/Add to Favorites, and a menu item is highlighted, add the option to the Favorites section of the menu and also to the favorites.txt file
  * If user clicks Favorites/Delete from Favorites, and a menu item is selected in the Favorites section, delete the option from the favorites.txt file, and remove the item from the Favorites section of the menu.
  * If user clicks Help/About, show a popup with the current version information.
  * If user clicks Fiscal Year, and then a different fiscal year, change the current fiscal year for the user to the chosen fiscal year.
