We had a virtual meeting for meeting 8.

For Sprint 4 we completed the following user stories:

1.  	Ability to mark a card as favourite
On every card, there is now a star on the top right corner of the card. If the user clicks on the star, it will turn yellow and add the favourited card to the favourites deck.
If the user clicks the favourites deck, the newly added card will be in the deck.
If the user clicks on the star for a second time, the card will be removed from the favourites deck.

 

2.  	Toggle hint

On the settings screen, there is now a hint toggle checkbox that allows the user to decide if they want the hint mode to be on or off. If the hint toggle is checked, then the hint will be displayed on the cards. If the hint toggle is unchecked, then the hint mode will be turned off. 


3.  	Detailed quiz review page

After a user has successfully completed a quiz, they can now review their results with a newly created activity that opens up if the user decides to review his quiz. The user can then see the questions he got wrong (forgot) and those he got correct (remembered).


We have attached videos showing how the features work to each user story.


We have also updated all of our class diagrams. You can see them in our wiki.


Finally, our espresso tests have been extremely flaky when we run them on Jenkins. As such, we would like to change our PR policy to run all espresso tests locally before merging our PRs (and put screenshot showing that they pass on the PR). Please let me know what you think of this.


Plan for next sprints:

For Sprint 5, we plan on completing the following user stories:

1.  	Multiple choice questions

We would like to create a new type of deck that supports multiple choice questions.

 

2.  	Favourites overview

We would like to overview which cards in the cardlist are favourited.

 

3.  	Change timer color

When in quiz mode, when there are 10 seconds left, the timer should change colors.

 

For Sprint 6, we plan on completing the following user stories:

1.  	Keep track of quiz history

The user should be able to see the history of their quiz results

 

2.  	Hint text-to-speech

Add the text to speech feature for the hint field

 

3.  	Display questions on quiz results overview

When you view the quiz results, you should be able to click on the question1 and then a popup

with the question will appear.