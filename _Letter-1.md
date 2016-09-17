**An email from client**
Anna and Kaarel:

Your groups will be producing software that has the same functionality, and generates the same data, with one exception: the Windows app creates tests; the Android app imports tests from the Windows app, via the web service. On phones, I felt that managing tests would be too awkward. (But I could easily be wrong about that.)
 
However, I think you both should start by just filling the test table with sample data in code. This will let you begin immediately on the heart of the app: the screen that shows the client's complete assessment history. This is where users will spend 90% of their time.

Both apps will use SQLite for the local database. I’ve attached a little “DBController" class (in c# and java) to give you an idea of what’s needed. Windows also requires the SQLitePLC package, downloaded through the Nuget package manager.

I’m proposing a rather odd table structure. It’s an experiment. I’m trying to minimize the number of tables, and thereby reduce the complexity and cost of communicating with the web service. But I’m eager to hear your thoughts about it (and possible objections).

Now I’ll list the software's main tasks, and the tables associated with those tasks. All fields are of type String unless otherwise noted. 

Each table needs "updated” and “uploaded” fields for syncing. For your projects, you can ignore the “uploaded” fields. But set “updated” to the current date/time whenever you save a record.

1. Add a new client, or select an existing client.

CLIENTS Table

clientID (UUID)
firstName				
lastName
groupName
email
gender (boolean)
birthDate (data/time)

appDates
A list of the dates on which the client was assessed. 
The date format is YearMonthDay: 20161101 20150930 20140123 …

appraisers
A list of the people who performed the assessments: name#name#name#… 
The names are separated by a special character. —> This will be a common storage pattern: a list of character-separated items. Choose a character that can’t be typed, not the ‘#’ that I’ve used here. Of course, when you know the items will only be numbers, you can just use spaces.

updated (data/time)
uploaded (data/time)


2. Choose the tests that comprise the client’s assessment. (For existing clients, who already have tests associated with them, this step might not be necessary.)

TESTS Table

testID (UUID)
name
description

units
The type of units for a test result, like reps or points or kg or cm.

ratingWords 
A list of the possible rating words for a test result: Poor#Fair#Good#Very Good#Excellent

interpretations 
A list of the possible rating interpretations for a test result: Poor means…#Fair means…#Good means…#Very Good means…#Excellent means...

ratings
A list of the possible numeric ratings for a test result: 0 1 2 3 4. 
A test can have between 2 and 5 possible ratings (or no ratings at all.)

ages 
A list of age ranges for the rating.
A list of “20 30 40” means four age ranges: 0-19, 20-29, 30-39, 40+
An empty list means all clients are evaluated equally, regardless of the age

normsF 
A list of the scores that separate one rating level from the next. 
For example, "0 12 34.4 45 66.8 100" means that test scores:
	0 up to 12 	= rating 0, Poor
	12 up to 34.4 	= rating 1, Fair
	34.4 up to 45 	= rating 2, Good
	45 up to 66.8 	= rating 3, Very Good
	66.8 to 100 	= rating 4, Excellent

If a test has different ratings for different ages, there will be more than one list of scores, each separated by the special character. For example "0 12 34.4 45 66.8 100#0 13 35.7 48.0 76 110#0 18 39 55 76.2 120” would indicate 3 age ranges.

The first and last number of each range (0 and 100 in the example above) define the range of acceptable scores for the test. All scores below 0 or about 100 should be flagged as invalid.

normsM
The same as normsF, except for male clients.

weight
The sum the rating points gives an overall health assessment score. However, the user may want to give some tests more “weight” in the assessment than others. Therefore, each test has a weight property. A weight of 1 is neutral. When overall scores are computed (both for individual health categories as well as for the assessment as a whole) the test result rating is multiplied by the test weight.

formulaF
A test can be a user-supplied formula (a simple equation) which contains the results of other tests. When a test result is entered, any formulas which contain that test should be evaluated.

formulaM
The male version of the female formula (formulaF).

decimals (integer)
The number of decimal places of accuracy that a test result needs: 0, 1, or 2. (Useful for formulas, and for presenting test results in reports.)
This field is also used to identify non-numeric test types:
-1 means the test marks the start of a health categories, like “Anthropometry"
-2 means the test marks the start of a logical group of tests within a health category.
(For example, skinfolds and girths are logical groups of tests within the Anthropometry category.)
A null value means the test records text, like an observation or the answer to a question.

position (integer)              
The position of the test within the list of tests. 
The user must be able to order the tests by dragging and dropping them to new positions.

updated (data/time)
uploaded (data/time)


PRESETS Table
name
tests
A list of test IDs: testID#testID#testID#testID#testID#testID#testID#testID#testID#…

A ‘preset’ lets users quickly choose a group of tests for a new client. Users create presets by saving the test IDs of the currently selected client to the Presets table, and giving it a name.


3. Record the test results.
RESULTS Table

clientID (UUID)
testID (UUID)

scores 
A list of scores for the test, one for each assessment date: 12.5 12.7 13.1 ...		

notes 
An optional list of notes for the test, one for each assessment date: note#note#…	

trials 
An optional list of trials for the test, 3 for each assessment date: 12 12.5 12.6#13.5 13.1 13#…
Some tests/measurements (like skinfolds) should be done 3 times to ensure accuracy. The user enters the trials, then the software records the average of the closest two trials as the test result.

updated (data/time)
uploaded (data/time)
