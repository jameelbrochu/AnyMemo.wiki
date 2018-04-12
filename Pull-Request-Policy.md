**Before merging a pull request:**
1. All members who did not make changes must be reviewers.
2. At least two reviewers must have thoroughly reviewed the code, commented and approved.
3. If bugs are identified, create a bug.
4. Run the continuous integration and make sure the build passes.
5. Add a link to the CI report or attach the pdf of the report.
6. Run espresso tests locally and add screenshots of passing tests to the pull request.
7. Test the features in  the list below manually.
8. Ensure the newly added code is approved by the Static Analysis Tool which is run on Jenkins.

**After merging the pull request:**
1. After merging the pull request, close all completed issues associated with the pull request.
2. Update the class diagram.

**List of espresso tests to run:**
* org/liberty/android/fantastischmemo/test/ui/FavouriteTest.java
* org/liberty/android/fantastischmemo/test/ui/shuffleTest.java
* org/liberty/android/fantastischmemo/test/ui/HintToggleCheckboxTest.java
* org/liberty/android/fantastischmemo/test/ui/HintTest.java
* org/liberty/android/fantastischmemo/test/ui/TimerTest.java
* org/libertyandroid/fantastischmemo/test/ui/QuizHistoryTest.java
* org/libertyandroid/fantastischmemo/test/ui/MC_Edit.java
* org/libertyandroid/fantastischmemo/test/ui/MC_Study.java
* org/libertyandroid/fantastischmemo/test/ui/MC_AnswerNotSelected.java


**Features to test manually:**

A. Timer mode for quizzes - ([User Story #32](https://github.com/jameelbrochu/AnyMemo/issues/32))
  1. Click on quiz mode 
  2. Verify that there is a checkbox for timer mode 
  3. If timer mode is checked, verify that a “Set time” textbox is displayed 
  4. If timer mode is unchecked, verify that the “Set time” textbox is hidden 
  5. If timer mode is checked, and I start the quiz, then the countdown timer should be displayed on top right. 
  6. If time mode is unchecked, and I start the quiz, then there should be no countdown timer that should be displayed on top right.  
 
B. Timer text colour and sound - ([User story #88](https://github.com/jameelbrochu/AnyMemo/issues/88))
  1. On quiz mode, check the timer mode checkbox
  2. Click on start quiz 
  3. Verify that the countdown has started
  4. If I am still not done the quiz, and I have more than 10 seconds left, the countdown timer is displayed in Grey. 
  5. If I am still not done the quiz, in the last 10 seconds, the countdown timer is displayed in Red.
  6. If I am still not done the quiz, in the last 5 seconds, an alarm sound is played. 

C. Create detailed results page to review quiz - ([User story #87](https://github.com/jameelbrochu/AnyMemo/issues/87))
  1. Start the quiz 
  2. Verify that the quiz can be played 
  3. At the end of the quiz, verify that there is a "Review" button 
  4. When the "Review" button is clicked, verify that the correct questions are displayed in green and the incorrect questions are displayed in red.
  5. Verify that the score is displayed bottom center. 