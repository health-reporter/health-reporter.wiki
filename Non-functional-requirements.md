# Requirements

**Portability**
* The application is expected to run on Windows.

**Usability**
* The average user of the application must be able to use the main features of the application (adding and updating tests, clients and appraisals) without any difficulties with minimal or no assistance within the first 10 minutes.
* Adding and updating tests, clients and appraisals should not take more than 4 steps.

**Robustness**
* The user should see a notification message if he/she tries to insert invalid data into the text fields.

**Performance**
* Client’s complete appraisal history must be loaded within a second.
* Each letter typed into the field for searching a client must filter (show fewer) clients instantly. There should be no lag whatsoever while the user types in the search box.

# Initial architectural choices
In order to complete the project, we are planning to use the following technologies:
* C# as the programming language
* .NET as the main framework
* SQLLite as the database management system