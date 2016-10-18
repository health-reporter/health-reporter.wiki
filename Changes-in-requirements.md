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

> A user shall be able to add tests of a selected appraisal to a preset.

### 3

Added a new requirement:

> A user shall be able to add new categories to the Tests view.