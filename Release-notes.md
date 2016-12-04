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
4. Removed the "New test", "New age group" and "New category" buttons from the "Tests" tab and placed them inside one single button (![](http://i.imgur.com/qTJmQK3.png)) that lets you do everything from one place.
5. Removed radio buttons for genders and age ranges and put tab controls instead in the "Tests" tab.
6. The "New category" screen that opens from the "Tests" view does not span the whole window anymore. You can now see the underlying content.

## Added features

### "Clients" tab

1. Added a functionality to open the "Client Appraisal History" screen from the "Clients" tab.

### "Tests" tab

1. Completed a functionality to show tests in the "Tests" tab.
2. Completed a functionality to add new tests to the system from the "Tests" tab. Press the ![](http://i.imgur.com/qTJmQK3.png) button, and then choose "New test" to do so.
3. Completed a functionality to add new ratings to the system. Press the ![](http://i.imgur.com/qTJmQK3.png) button, and then choose "New age group" to do so.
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
3. Added a functionality to go to the "New Appraisal" screen from the "Client Appraisal History" screen and back.

### "Select Tests for Appraisal" screen

1. Added a functionality to select tests for an appraisal in the "Select Tests for Appraisal" screen. You cannot do anything else with them though.

### "New Appraisal" screen

1. Added a functionality to insert an appraiser's name and choose a date of an appraisal in the "New Appraisal" screen. You cannot do anything else yet.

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
6. The "New Appraisal" screen and the logic behind it are also not yet fully finished.

# 4th iteration

## Enhancements

1. You can now rename test categories.
2. The "Client Appraisal History" screen is much bigger that before, which makes it more convenient to use.
3. The "No Cards" message that was shown when no client was chosen has been changed to a more intuitive "No information to show" message.
4. A datepicker for selecting a client's birthdate now shows years first, so you do not have to go from days to months and from months to years anymore.
5. Right after you've chosen a test or a client, a cursor now goes straight to the Name input field, which improves navigation by keyboard.
6. When you click on the First Name input field in the "Clients" tab, the "No Name" disappears, so you do not have to backspace it yourself. Same applies for the Last Name input field.
7. In the "Tests" tab, the "New age group" and "Delete age group" options are now placed near the age groups themselves, which is hopefully a more intuitive way to add and delete age groups.
8. An "Add ratings" button in the "Tests" tab has been moved to the Ratings area, so that adding ratings could be more intuitive.
9. For every popup window, the Esc key now closes it without saving anything and Enter leads you to the next screen or back to the parent screen saving all the data.
10. Adding new test categories is now performed right in the Tests screen. No new screens are shown.
11. When you click on the appraiser's name in the "New Appraisal" screen, "Enter Name" disappears, so you, once again, do not have to backspace anything.
12. When clicking on a cell in the table in the "Client Appraisal History" screen, only that cell gets selected - not the whole row.
13. When you click on the Name input field in the "Tests" tab, the "No Name" disappears, so you do not have to backspace it.
14. The message window appearing after the "New age group" in the "Tests" tab has been chosen is now hopefully more helpful to new users, as it shows an example of what needs to be inserted.
15. Added 4 tooltips for Weight, Units, Decimals and Ratings fields that tell users why these fields are necessary and what needs to be inserted into each one of them. In order to read them, hover over the "?" sign next to the labels for the fields.
16. You can now navigate in the "Client Appraisal History" screen appraisal history table with a Tab key from top to bottom, which makes it easier to insert data for a particular appraisal.
17. `TODO`

## Removed features

1. Removed subcategories for tests.

## Added features

### "Client Appraisal History" screen

1. Added a column in the appraisal history table with a name of "Units", showing units of measurement for every test.
2. Added a label that shows a client's group under the client's name, age and sex.
3. Added a functionality to show all the tests that have been added to the appraisal history table.
4. Added a functionality to insert test scores for each test in the appraisal history table. Just select a cell and insert a test result to do so.
5. Added a label, which for each test result shows a rating age range that the client's age falls into.
6. Added a functionality to show rating scales with different colors and explanations of the colors in the bottom of the "Client Appraisal History" screen.
7. Added a functionality to show overall scores for health categories in percents. You can find them in the table on the left side of the "Client Appraisal History" screen, under the "Appraisals by Category" label.
8. Added a functionality to show test results for particular categories. Choose a category under the "Appraisals by Category" label to see them.
9. Added a functionality to show a client's test score as a bold black line above the colorful rating scale in the bottom of the "Client Appraisal History" screen.
10. Added a functionality to add and show notes for test results. You can find notes after clicking on any test result cell. They will be seen in the bottom left corner of the "Client Appraisal History" screen.
11. Added a functionality to show a colourful dot next to a test name in the appraisal history table that indicates how good the latest client's results are for this particular test.

### "Select Tests for Appraisal" screen

1. Added a functionality to show presets. Presets are shown on the right side of the "Select Tests for Appraisal" screen.
2. Added a functionality to add new presets, giving them a name. Select tests and press "Add these tests to a preset" button to do so.
3. Added a functionality to see what tests are in the presets. Choose a preset and add "View tests" to do so.
4. Added a functionality to delete presets. Select a preset and press the trash bin icon to delete it.
5. Added a functionality to show tests within each category. They are shown in the left part of the "Select Tests for Appraisal" screen.
6. Added a functionality to select tests and presets and add them to the appraisal history table. Press "Ok" to do so.

### "New Appraisal" screen

1. Added a functionality to create new appraisals, after the name of the appraiser and the date of the appraisal have been selected. After creating a new appraisal, a new column is added to the appraisal history table in the "Client Appraisal History" screen.

## Fixed bugs

1. Application crashes when rating/meaning combobox dropdown is open and user changes gender tab. [[issue](https://github.com/health-reporter/health-reporter/issues/97)]
2. Change in clients view genders dropdownlist values from 1/0 to Male/Female. [[issue](https://github.com/health-reporter/health-reporter/issues/98)]
3. In test view user can't enter decimals to score column (normF/normM). [[issue](https://github.com/health-reporter/health-reporter/issues/99)]
4. After returning from the Client Appraisal History view to the Clients view, the gender of the selected client is reset. [[issue](https://github.com/health-reporter/health-reporter/issues/100)]
5. Test categories can't be deleted. [[issue](https://github.com/health-reporter/health-reporter/issues/101)]
6. Rating description overwrites all ratings. [[issue](https://github.com/health-reporter/health-reporter/issues/108)]
7. When searching for a client that does not exist, the program shows you the input fields for that client. [[issue](https://github.com/health-reporter/health-reporter/issues/111)]
8. Remove the subcategory dropdown from the Tests view. [[issue](https://github.com/health-reporter/health-reporter/issues/115)]
9. Add a field to select a weight for a test. [[issue](https://github.com/health-reporter/health-reporter/issues/116)]
10. The Select Tests for Appraisal view should not go after the New Appraisal view. [[issue](https://github.com/health-reporter/health-reporter/issues/118)]
11. Age for particular clients is not correctly calculated. [[issue](https://github.com/health-reporter/health-reporter/issues/126)]
12. Program crashes after creating a new appraisal with a preset and then deleting a test that belongs under the preset. [[issue](https://github.com/health-reporter/health-reporter/issues/130)]
13. Ratings should not be a required field. [[issue](https://github.com/health-reporter/health-reporter/issues/131)]
14. When a client is chosen, after typing in one letter in a "search" or "searchAllClients" textboxes, the cursor disappears. [[issue](https://github.com/health-reporter/health-reporter/issues/134)]
15. When changing age tabs in test view, last added rating will not be saved to db in some cases. [[issue](https://github.com/health-reporter/health-reporter/issues/139)]
16. When groupsDataGrid and catsDataGrid selections have not yet been changed, it is impossible to rename a default group/category. [[issue](https://github.com/health-reporter/health-reporter/issues/140)]
17. After renaming a group/category and hitting ENTER, the next row gets selected. [[issue](https://github.com/health-reporter/health-reporter/issues/141)]