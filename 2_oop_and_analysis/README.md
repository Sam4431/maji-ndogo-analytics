# Maji Ndogo Agriculture: From Raw Survey to a Defensible Recommendation

## The Business Problem

The Ministry's farm survey held 5,654 field records that were slow to search, easy to corrupt, and spread across four database tables. The Minister needed a crop recommendation for the northern highlands by Friday morning.

## The Tech Stack

Pandas and SQL (joining four tables into one analysis), object-oriented Python (a validated `Field` class with subclasses), search and sorting algorithms with Big O analysis, and `filter`/`map` with lambdas.

## The Deliverable

Binary search finds a field's yield by halving the sorted list each step, and returns `None` cleanly when the ID doesn't exist. This keeps lookups fast as the survey grows.

![Binary search finding a field and returning None for a missing ID](images/01-binary-search.png)

The `Field` class accepts a valid pollution reading (0.09) and rejects 7.5 with a clear error, so bad data is stopped at entry instead of skewing an average.

![Field class rejecting an invalid pollution value](images/02-bad-value-rejected.png)

Grouping and filtering the joined data shows tea has the most above-average fields, so the recommendation can be traced to the data.

![Analysis identifying tea as the top-performing crop](images/03-top-crop-tea.png)

The work was published as a series of small, descriptive commits, one step at a time.

![Git log showing a sequence of scoped commits](images/04-git-log.png)

## So What?

The Ministry gets a recommendation of tea for the cool, clean, high-elevation highland plots, backed by steps it can check. The survey system also keeps working as the data grows and protects itself from bad entries.
