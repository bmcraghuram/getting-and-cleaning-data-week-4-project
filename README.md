# Human activity recognition — tidy-data exercise

**Historical coursework/reference | R data preparation**

## Objective
Transform the UCI Human Activity Recognition smartphone measurements into a subject-by-activity summary table for a course exercise.

## Files
- [run_analysis.R](run_analysis.R) — archived R transformation script.
- [CodeBook.md](CodeBook.md) — variable descriptions and transformations.
- [tidySet.txt](tidySet.txt) — archived output.

## Workflow
1. Download and extract the course UCI HAR archive.
2. Read training/test measurements, labels and subject identifiers.
3. Bind records and select mean/standard-deviation measurements.
4. Join the activity label dictionary and name columns.
5. Aggregate by subject and activity; write `tidySet.txt`.

## Reproduction
Install R and the `plyr` package. From the repository root, run `source("run_analysis.R")` in R. The script downloads an older course URL, which may need an authorized replacement. Check the archived output before rerunning because the script writes to the same filename.

## Attribution and limitations
The script explicitly identifies [wdluft/getting-and-cleaning-data-week-4-project](https://github.com/wdluft/getting-and-cleaning-data-week-4-project) as copied source material and states that it is not a new submission. It is retained as a learning reference, **not an original implementation or independent research contribution**. Column selection, aggregation behavior and present-day execution have not been independently verified. Combining the training/test sets is appropriate only for this descriptive exercise, not for evaluating a predictive model.
