# 2nd iteration

## Added features

### "Clients" tab

1. Added a "Clients" tab.
2. Added a "Total" label in the "Clients" tab that denotes a total number of clients in the system.
3. Added a table in the "Clients" tab where all the user's clients information is.    
4. Added a functionality to add new clients in the "Clients" tab. In order to do that, an "Add new client" button must be clicked, which opens a "New client" screen. In it, all the required fields must be filled and "Create" button pressed. After a client has been created, he/she is shown in the table in the "Clients" tab.
5. Added a functionality to update existing clients. It is done by pressing the ![](http://i.imgur.com/jxFANWr.png) button next to the row where the client's information is, updating necessary fields and pressing the "Update" button.
6. Added a functionality to go back from the "New client" and "Update client" screen back to the "Clients" table by pressing the "Back" button.
7. Added form validation for the "New client" and "Update client" screens. If incorrect input or no input has been typed, it will not be possible to create/update a client.
8. Added a functionality to delete existing clients in the "Clients" tab. Press the ![](http://i.imgur.com/NJYd2XE.png) button to do so.
9. Added a search functionality in the "Clients" tab. It is now possible to search clients by first name, last name and group name.
 
### "Tests" tab  
  
1. Added a "Tests" tab.  
2. Added a "Total" label in the "Tests" tab that denotes a total number of tests in the system.
3. Added a functionality to add new categories for tests in the "Tests" tab. In order to do so, press the "Add new category" button, fill in the name field, choose a parent category (if needed and if you've previously created one) and press "Create".
4. Added a functionality to add basic tests in the "Tests" tab. To do so, press "Add new test" button, fill in the fields for name and description of the test, choose a category and press "Create".
5. Added a functionality to go back from the "New category" screen back to the "Tests" table by pressing the "Back" button.

## Fixed bugs
  
1. Fixed a bug that prevented the program from closing after the application window has been closed. [[issue](https://github.com/health-reporter/health-reporter/issues/32)]
2. Fixed a bug that showed an "Input string was not in a correct format" error when adding new clients. [[issue](https://github.com/health-reporter/health-reporter/issues/33)]

## Known issues

1. The search in the Clients table view is not implemented according to the requirements. [[issue](https://github.com/health-reporter/health-reporter/issues/56)]
2. Showing sub-categories in the "Tests" tab is not yet implemented.
3. Tests in the "Tests" tab are not correctly shown.
4. Adding new tests in the "Tests" tab is implemented only partially.

# 3rd iteration

## Enhancements

1. Gave a completely new look and feel to the "Clients" and "Tests" tabs.
2. Application now saves changes in the "Tests" and "Clients" tabs automatically. You do not need to press "Update", "Save" or "Cancel" buttons anymore.
3. Instead of inserting rating words manually in the "Tests" tab, you can now choose them from a drop-down menu.
4. Removed the "New test", "New age group" and "New category" buttons from the "Tests" tab and placed them inside one single button (![](http://s13.radikal.ru/i186/1611/3c/8b643c9de46a.png)) that lets you do everything from one place.
5. Removed radio buttons for genders and age ranges and put tab controls instead in the "Tests" tab.
6. The "New category" screen that opens from the "Tests" view does not span the whole window anymore. You can now see the underlying content.

## Added features

### "Clients" tab

1. Added a functionality to open the "Client Appraisal History" screen from the "Clients" tab.

### "Tests" tab

1. Completed a functionality to show tests in the "Tests" tab.
2. Completed a functionality to add new tests to the system from the "Tests" tab. Press the ![](http://s13.radikal.ru/i186/1611/3c/8b643c9de46a.png) button, and then choose "New test" to do so.
3. Completed a functionality to add new ratings to the system. Press the ![](http://s13.radikal.ru/i186/1611/3c/8b643c9de46a.png) button, and then choose "New age group" to do so.
4. Added a functionality to delete tests from the "Tests" tab. To do so, press the ![](http://s018.radikal.ru/i519/1611/2b/24225ca51373.png) button at the bottom of the "Tests" tab.
5. Added a functionality to update tests' data in the "Tests" tab. Just select a test you want to update with your mouse and make changes. The changes will be saved automatically.
6. Finished a functionality to show test categories and subcategories in the "Tests" tab.
7. Added a "Rating" column for the norms table in the "Tests" tab.
8. Added a functionality to update ratings in "Tests" tab.
9. Added a functionality to search tests by name in the "Tests" tab.

### "Client Appraisal History" screen

1. Added a label showing the first name, last name, age and gender of a selected client in the "Client Appraisal History" screen.
1. Added a functionality to go back from the "Client Appraisal History" screen to the "Clients" tab.
2. Added a functionality to go to the "Select Tests for Appraisal" screen from the "Client Appraisal History" screen and back.
3. Added a functionality to go to the "New Appraisal view: Step 1" screen from the "Client Appraisal History" screen and back.

### "Select Tests for Appraisal" screen

1. Added a functionality to select tests for an appraisal in the "Select Tests for Appraisal" screen. You cannot do anything else with them though.

### "New Appraisal view: Step 1" screen

1. Added a functionality to insert an appraiser's name and choose a date of an appraisal in the "New Appraisal view: Step 1" screen. You cannot do anything else yet.

## Fixed bugs

1. The search in the Clients table view is not implemented according to the requirements. [[issue](https://github.com/health-reporter/health-reporter/issues/56)]
2. Rating is not saved to the db when user only changes rating or rating word (from drop-down). [[issue](https://github.com/health-reporter/health-reporter/issues/84)]
3. Ratings and rating_labels are not updated when test is updated. [[issue](https://github.com/health-reporter/health-reporter/issues/58)]
4. When there are no categories and the user chooses to create a new test, the program crashes. [[issue](https://github.com/health-reporter/health-reporter/issues/86)]
5. The program lets you create a test category without a name. [[issue](https://github.com/health-reporter/health-reporter/issues/92)]

## Known issues

1. Application crashes when rating/meaning combobox dropdown is open and user changes gender tab. [[issue](https://github.com/health-reporter/health-reporter/issues/97)]
2. Change in clients view genders dropdownlist values from 1/0 to Male/Female. (in database values are saved as 1/0 according to the gender) [[issue](https://github.com/health-reporter/health-reporter/issues/98)]
3. In test view user can't enter decimals to score column (NormF/NormM). [[issue](https://github.com/health-reporter/health-reporter/issues/99)]
4. After returning from the Client Appraisal History view to the Clients view, the gender of the selected client is reset. [[issue](https://github.com/health-reporter/health-reporter/issues/100)]
5. The "Select Tests for Appraisal" screen and the logic behind it are implemented only partially.
6. The "New Appraisal view: Step 1" screen and the logic behind it are also not yet fully finished.