Note: this is written mostly from a front end/react perspective but the philosophy applies to all mission critical systems

# "Write tests. Not too many. Mostly integration."
Taken from the post by Kent C Dodds (recommended): https://kentcdodds.com/blog/write-tests

## Testing should bring confidence
If you feel uncomfortable that something could break when working on it, this is likely an indication that there may not be enough testing around it. The value of tests is how much confidence they bring you in being able to make changes that could break a project.

## Closing the feedback loop
Having tests running at all times in your editor and re-testing as you save files reduces context switching and stops you from having to switch back to the browser for manual testing. The truest test will always be manual, but to log a bit of data or isolate a very specific edge case, testing will save time.

## Areas for testing should be prioritised based on two factors:
1. How critical is it to the project? Put another way, can we afford for it to break? E.g. we may be able to handle a deals page like "sim free deals" page breaking, but it's more important to keep the checkout stable.
2. How likely is it to change in the future? E.g. The help page is not likely to be refactored significantly in the next couple of years, but we have had 3 iterations of checkout live over the past year.

## [Don't test implementation details](https://kentcdodds.com/blog/testing-implementation-details)
"Implementation details are things which users of your code will not typically use, see, or even know about."
