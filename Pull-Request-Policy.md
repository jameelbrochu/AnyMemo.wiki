Before merging a pull request:
1. All members who did not make changes must be reviewers.
2. At least two reviewers must have thoroughly reviewed the code, commented and approved.
3. If bugs are identified, create a bug.
4. Run the continuous integration and make sure the build passes.
5. Add a link to the CI report or attach the pdf of the report.
6. Run espresso tests locally and add screenshots of passing tests to the pull request.
7. Test the features in  the list below manually.
8. Ensure the newly added code is approved by the Static Analysis Tool which is run on Jenkins.

After merging the pull request:
1. After merging the pull request, close all completed issues associated with the pull request.
2. Update the class diagram.

List of espresso tests to run:
* org/liberty/android/fantastischmemo/test/ui/FavouriteTest.java
* org/liberty/android/fantastischmemo/test/ui/shuffleTest.java
* org/liberty/android/fantastischmemo/test/ui/HintToggleCheckboxTest.java
* org/liberty/android/fantastischmemo/test/ui/HintTest.java
* org/liberty/android/fantastischmemo/test/ui/TimerTest.java

Features to test manually:
1. Timer text colour and sound - When there are 10 seconds left, the timer should turn red. When there are 5 seconds left, a countdown sound should begin. (User story #88)