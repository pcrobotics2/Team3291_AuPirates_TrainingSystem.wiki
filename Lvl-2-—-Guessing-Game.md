So you've created a basic guessing game.    Let's quick review what you've learned so far.

You've learned:
* Defining variables
* Defining an object based on an outside class
* Conditional statement (if-then-else)
* User input
* Output

While it was fun to create a little game, the game isn't as fun as it could be to play.   Wouldn't it be better if you had more than one guess before it ends, say 5?   What about infinite guesses?

## Prepare
1. Make sure your previous project was saved, committed, and pushed to Github.

## Steps to Start
1. Create a branch from the branch you created in Lvl 1.
* **NOTE**: Look at the steps in the [Lvl 1 Lesson](https://github.com/pcrobotics2/Team3291_AuPirates_TrainingSystem/wiki/Lvl-1-%E2%80%94-Let's-Get-Rolling) or in the [Control Time](https://github.com/pcrobotics2/Team3291_AuPirates_TrainingSystem/wiki/Lvl-0-%E2%80%94-Stage-2-%E2%80%94-Control-Time-(Git)#have-repository-will-develop) lesson.
* New branch name should be first letter of your first name, first letter of your middle name, last name, lvl02, four digit year, two digit month, two digit day.
> * Example: DeWayne A Cameron on 06/13/2021 would be dacameron-lvl02-20210613
* When it asks for a ref select your previous branch.
> * Example: Lvl 1 branch for DeWayne A Cameron on 06/06/2021 was dacameron-lvl01-20210606.

2. Open Main.java and get coding!
## Project
### 5 Guesses
* Create a loop that loops 5 times that contains the following functionality:
> * The user prompt
> * Update the guess check:
> > * To exit the loop on a successful guess
> > * To tell the user to try again on an unsuccessful guess
> > * To tell the user how many tries they have left
> > * To tell the user if their guess was higher or lower than the rolled number
> * After the loop has run determine if the user has successfully guessed or not.
* **Hint**: There are multiple ways to do a loop to do this.

### Infinity Guesses
#### Pre-Task
* Before doing this, make sure your changes for 5 Guesses are saved, committed, and pushed to Github.
* In Source control, Select '...'->Tags->Create Tag.
* Your cursor will be placed in a text box that says "Tag name".   Enter five_guesses and press Enter.
> * A git tag is a way to bookmark a particular version of the code that you may want to share or revisit.   Sort of a save point of a specific save point.
* Now enter a message to go with the tag.
* Once again push to Github. 

#### Task
* Change the 5 Guesses loop to one that can loop and any functionality in it to end when:
> * The user guesses the correct value exit the loop.
> * The user presses any character not an integer.
> * **HINT**: If you haven't already done this in on your own in a previous lesson/step, find a way to check the user input for number of characters, and if they are numbers or not.  You can ask for help, but you're encouraged to Google, or some other search engine, ways to do this.   Healthy struggling can help understanding and learning, but only you know when struggling isn't helpful for you anymore.
