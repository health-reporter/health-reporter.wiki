# 2nd iteration

## Non-functional requirements

### 1

> Client’s complete appraisal history must be loaded within 3 seconds.

was changed to

> Client’s complete appraisal history must be loaded within a second.

### 2

> Searching a client must not take more than 5 seconds.

was changed to

> Each letter typed into the field for searching a client must filter (show fewer) clients instantly. There should be no lag whatsoever while the user types in the search box.

## Functional requirements

### 1

> A user shall be able to add new tests into the system from Clients appraisal history view.

was changed to

> A user shall be able to add tests to the selected appraisals.

### 2

Added a new requirement:

> A user shall be able to add new categories to the Tests view.

# 3rd iteration

## Functional requirements

### 1

Added a new requirement:

> A user shall be able to add new client groups to the system.

# 4th iteration

## Functional requirements

### 1

> A user shall be able to add new presets when creating a new appraisal.

was changed to

> A user shall be able to add new presets when adding tests to appraisals.

### 2

> A user shall be able to delete presets when creating a new appraisal.

was changed to

> A user shall be able to delete presets when adding tests to appraisals.

### 3

> A user shall be able to view presets when creating a new appraisal.

was changed to

> A user shall be able to view presets when adding tests to appraisals.

### 4

Deleted the requirement

> A user shall be able to enter formulas to compute additional health indicators.

This functionality has not been critical from the beginning. When the time to implement it has come, we realized that it may have required changing the internal structure of the application so that it could work, and that it is too difficult to do. Furthermore, due to the fact that we have spent a good part of the 3rd iteration redoing the design of the app, which has seriously held the progress back, we found ourselves in the situation when we just didn't have time to make such drastic changes. We hence decided to leave this feature out of the final version.