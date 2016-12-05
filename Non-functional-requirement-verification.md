# Requirements related to usability

## The average user of the application must be able to use the main features of the application (adding and updating tests, clients and appraisals) without any difficulties with minimal or no assistance within the first 10 minutes.

To verify this requirement, we have chosen five end users to allow them to use our application and see how easy it is for them. We have briefly described the main purpose of the application to each one of them and asked them to use it for 10 minutes. During these 10 minutes, we asked them to try and

1. add a client,
2. add a test,
3. and add an appraisal,

which are three the most fundamental features of our app. We have monitored the actions of each of the users for 10 minutes.

### User 1

[[video](https://www.youtube.com/watch?v=1bQE0QuppRc&feature=youtu.be)]

* **Age:** 35
* **Computer proficiency:** intermediate
* **External support:** no
* **Results:** during the 10 minutes, the user has successfully created a client, a test and an appraisal.

### User 2

[[video](https://www.youtube.com/watch?v=yWNYd-qvOtk&feature=youtu.be)]

* **Age:** 57
* **Computer proficiency:** intermediate
* **External support:**
  * the user needed help with translating some words into their native language;
  * the user did not understand how to save changes to clients, so we had to explain that everything is saved automatically;
  * the user needed help understanding what an appraisal is.
* **Results:** the user has successfully added a client and a test, however, they did not figure out a way to add an appraisal.

In this video, the "Add or show appraisals" button is called "Show appraisal history". Also there are no tooltips that appear when hovering over the big buttons with a blue border. This is due to using an older version of the app for this acceptance test.

### User 3

[[video](https://www.dropbox.com/s/f3p7mzgnbzw3hmq/Acceptance_testing.webm?dl=0)]

* **Age:** 19
* **Computer proficiency:** intermediate
* **External support:** the user couldn't figure out how to save inserted data. We had to explain that the application will save everything automatically.
* **Results:** during the 10 minutes, the user has successfully created a client, a test and an appraisal. However, while adding new test the user couldn't find a button for deleting age group and accidentally deleted the whole test. The user also said that UI elements should be larger.

Note that in the video you can see that there is a small bug with graphics in appraisal history. It was fixed afterwards.

### User 4

[[video](https://youtu.be/TjBBf54qjgM)]

* **Age:** 36
* **Computer proficiency:** Intermediate
* **External support:** No
* **Results:** the user created a client, a test and added an appraisal.

### User 5

[[video](https://www.youtube.com/watch?v=NrAVpM_n0Bk)]

* **Age:** 25  
* **Computer proficiency:** intermediate  
* **External support:** no  
* **Results:** the user created a client, a test and added an appraisal with no help, user also tested search mechanism.

Please note that this user is using an older version of the app.

## Verdict

The app passes the acceptance test, as most users manage to finish their tasks in the given time. However, some parts of the UI have to be redesigned in order for older users (age 55+) to understand the system better.

## Adding and updating tests, clients and appraisals should not take more than 4 steps.

### Adding a test

1. When on the "Tests" tab, choose a category for the test.
2. Click on the "+" button.
3. Click on the "New test" button.
4. Fill in the necessary fields.

### Updating a test

1. When on the "Tests" tab, choose a category where the test is.
2. Choose the test you want to update.
3. Update the necessary fields.

### Adding a client

1. When on the "Clients" tab, choose a group for the client.
2. Click on the "+" button.
3. Click on the "New client" button.
4. Fill in the necessary fields.

### Updating a client

1. When on the "Clients" tab, choose a group where the client is.
2. Choose the client you want to update.
3. Update the necessary fields.

### Adding an appraisal

1. When on the "Client Appraisal History" screen, click on the "New appraisal" button.
2. Fill in all the fields.
3. Press "Next".
4. (optional, if the tests for the appraisal history table have not yet been added) Click on the "Add tests" button and then select the necessary tests.
5. Fill in the cells in the appraisal history table with the necessary data.

### Updating an appraisal

1. When on the "Client Appraisal History" screen, fill in the cells in the appraisal history table with the new data.

## Verdict

Generally, performing all the above-named actions from the beginning to the end require 3 to 4 steps. Only one action may require more steps (adding new appraisal), if the tests for appraisals have not yet been added to the appraisal history table. Since adding tests can only be done once, the user does not have to add them later on if they don't need any more tests, hence minimizing the amount of steps required to 4. We, therefore, consider this requirement verified.