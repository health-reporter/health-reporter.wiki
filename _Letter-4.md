appraisals Table

- The type of the “date" field is DATE, not DATETIME. It has specific format: YYYYMMDD (which I described in my original email.) There can’t be two appraisals on the same day for the same client. In fact, your code must prevent the user from repeating a date.
- There is no “notes" fields in the appraisals table. (Putting one there shows a fundamental lack of understanding about the function of tests.)


appraisal_tests Table

- “note”, not “notes”. (Like score, not scores.)


tests Table

- “units”, not “unit”. In English, you can say “unit of measure”, but otherwise it’s always “units”.
- You are missing the “decimals” field completely. Is the purpose of this field not clear?


test_Categories Table

- You have no “position" field. How will you know in which order to present the categories? Is this to be inferred from the position number of the test somehow? And will all the position number adjust correctly when a test is dragged from one category and dropped in another? And what about the sub-categories? Do you have a clear idea how this will all work? I don’t.


preset_tests Table

- What advantage does a separate table for each testID give us, as opposed to storing all testIDs as a list in one field of the preset table? I can only think of disadvantages: more storage, more bandwidth, and more complexity.