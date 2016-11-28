 **Functional requirement**: A user must be able to add new tests to the system. [[issue](https://github.com/health-reporter/health-reporter/issues/23)]
  
**Precondition**: User is on the Tests view. There is at least one category already created. The user has chosen a category and clicked the „New Test“ button. The following empty fields become available:

1. **Name**
2. **Weight**. The user may want to give some tests more “weight” in the assessment than others. Therefore, each test has a weight property. A weight of 1 is neutral. When overall scores are computed (both for individual health categories as well as for the assessment as a whole) the test result rating is multiplied by the test weight.
3. **Units**. The type of units for a test result, like reps, points, kg or cm.
4. **Decimals**. The number of decimal places of accuracy that a test result needs: 0, 1, or 2. (Useful for formulas, and for presenting test results in reports.) This field is also used to identify non-numeric test types: -1 means the test marks the start of a health categories, like “Anthropometry" -2 means the test marks the start of a logical group of tests within a health category. (For example, skinfolds and girths are logical groups of tests within the Anthropometry category.) A null value means the test records text, like an observation or the answer to a question.
5. **Ratings for men**. For every rating, a user can insert
  1. **Age groups**. For every age group, a user can provide
    1. **Score**. Scores that denote the upper boundary of a norm range (12.4, 23.5, etc.).
    2. **Rating**. A color denoting how good the result is that falls into this norm range (red, orange, yellow, etc.).
    3. **Meaning**. Possible rating words for a test result (poor, fair, good, very good, etc.).
    4. **Description**. Possible rating interpretations for a test result ("Poor means that...", etc.).
  2. **Formula**. A test can be a user-supplied formula (a simple equation) which contains the results of other tests. When a test result is entered, any formulas which contain that test should be evaluated.
6. **Ratings for women**
  1. **Age groups**
    1. **Score**
    2. **Rating**
    3. **Meaning**
    4. **Description**
  2. **Formula**
7. **Description**

Required fields are: 1. and 3. A test can have zero or more age groups for ratings. If test has more than zero age groups for ratings then each age group must have at least two ratings. 

**Primary Actor**: System user  
  
**Main Success Scenario**:  
1) User enters all the required fields and, possibly, some or all not required fields.  
2) A new test has been automatically added and all changes automatically saved to the database.  
  
**Related mockups:**  
  
[[images/TestsView.png]]  
_Picture 1 - Tests view_