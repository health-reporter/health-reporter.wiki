In the Ratings table, I suggest that we replace the “labelId” BLOB field with a “rating” INT field, which would hold the numeric rating (0, 1, 2, 3, 4). 

In the rating_lables table we would need just id, name, interpretation. The id would be the testId concatenated with the rating number: UUID0, UUID1, UUID2, etc.

This would have two benefits:

1. No need for another UUID blob field, repeated endlessly.
2. No need to query the rating_labels table, if you only need the rating number.
You need the rating number a lot, and getting it must be fast: a) To show the rating color for every test (with ratings) on screen. b) To compute the overall health percents for each category, and for the appraisal as a whole.