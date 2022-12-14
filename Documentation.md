Welcome to the Grana-Game wiki!
# ***Grana***

![](https://media.discordapp.net/attachments/1051570125343572009/1051571498172813342/title.png?width=1440&height=567)

## **Documentation**

**Emma Li, Vincent Lauro, Ian Berry**
**Easton Area High School**

**2022-23**
# **Running the App**

This mobile application was developed in Dart using Android Studio and the Flutter Platform on Microsoft Windows. Contained within the competition submission is a folder named “FBLARoverAgenda” that contains a signed APK that was created for Android and iOS phones and emulators. Simply install the APK to your mobile device and run.



**Build Instructions**

Development Requirements:

- Microsoft Visual Studio 2022 // JetBrains Rider
- Unity SDK
	- Android & iOS Platforms
	- Version 2021.3.12f1
- Android Platform 28 SDK (Pie) or iOS emulator

In order to build you will need Android Studio for Mac or Windows. Upon opening the file in Android Studio, download all necessary packages by running 'flutter pub get' in the console. You will need to execute a debug version of either the FBLARoverAgenda.Android or FBLARoverAgenda.iOS project either on a simulator or by connecting an Android mobile device that has Developer Options and Enable USB debugging turned on.


# **Project Requirements**
**Topic**: In 2022, Wordle and similar word games were all the rage across the world. Develop a word game with rules and a theme of your choice.
- The game should be an executable game, either through the Internet or through a local installation.
- The game should contain a scoreboard.
- The game should contain a leaderboard and celebratory messages.
- The game should have a minimum of three levels.
- The game should have an instructional display.

|App Name			|Grana|
| :- | :- |
|Designed for Phone/Tablet|Cross-Platform Android / iOS |
|Mobile-based|Cross-Platform Android / iOS|
|Licensing and Terms of Use|<p>[The Terms of Service Page](#_bld3vvcj4jk1)</p><p>[The Privacy Policy Page](#_n58o1vz7c3uk)</p>|

# **Planning Process**

Our planning and development process utilized the Scrum Agile methodology, a common approach in industry.

- We started by looking at what we use for social media and what we would want in an app.

- To organize our project, we used Zenhub, a project management plugin for Github. We made the game features and official project requirements issues in Github Issues and later organized them with Zenhub. 

- We worked on issues in periods of three-week sprints. After each sprint, we held a sprint review to go over what went right, what went wrong, and how we could improve the development process.

- We also held weekly stand-up meetings to track each member’s progress and see where we needed help.

- We added and revised code on different branches in Github, so that we could ensure that code would be error-free before being committed to the master branch. 

- At the end of each sprint we would review whether the code was production-ready through the creation of a pull request.  While the pull request was open the team reviewed changes to production code. If the team warranted that the code was ready to commit to production, a pull request was accepted and merged into the master branch.

# Screenshots

## **Main Menu**
This is the first screen users see when they open the app. From here, users are able to navigate to the level select screen or select the tutorial.

##**Tutorial**
The tutorial screen has an overview of the game’s rules and goals. They can return to the main menu by clicking the menu icon in the top left corner.

##**Level Select
The level select displays an overview of all of the game’s available levels, with locked level’s being grayed out. Clicking on one of the levels will begin a game, which will take the player to the Gameplay Screen.

##**Gameplay Screen**
On the Gameplay Screen, players will be faced with the level’s unique base word, an input box and keyboard, a scoreboard, and a timer. Players can submit anagrams to add to their point total by typing in their words and pressing the submit button. If the word is a valid unused anagram, the text box will clear and the appropriate points will be added to the player’s score. Otherwise, the invalid word will be indicated by an error notification sound. The game runs until the timer reaches zero, at which point the user is taken to the Win Screen.

At any point, the user may pause the game by pressing the Pause button in the top left corner of the screen.

##**Pause Menu**
Pausing the game stops the in-game timer and pulls up a pause menu. From here, users can quit the level or resume the game, returning to the Gameplay Screen.

##**Win Screen
Upon winning the game, a new screen will appear congratulating the player. It shows the score, word, definition, and leaderboard for this level. Players can return to the Level Select by clicking the exit button in the top right.

**App Graphics**

![](https://user-images.githubusercontent.com/13600763/162629978-c8c84bb6-2aaa-4b6b-a554-31c023ce70b0.png)![](https://user-images.githubusercontent.com/13600763/162629979-031b359c-9352-4f44-91e1-a240898c8b1f.png)

The graphics of the application are intended to be bright and eye-catching, using the complementary colors blue and orange. Many of the assets use the same shiny orange tiles as the in-game keyboard to introduce thematic consistency across the user interface. The screentone background adds to the fun and bright style of the rest of the app.

# **Resources Used**

Google Flutter Development Kit - <https://flutter.dev/development>

#
# **Software and Services Used**
GitHub - <https://github.com/>

Github is an online source hosting service based around the Git version control system. We utilized Github to store source code revisions during this project.

GitKraken - <https://www.gitkraken.com/>

Gitkraken was utilized to manage code revisions, resolve merge conflicts, and test experimental branch features.

ZenHub - <https://zenhub.com/>

ZenHub was used to create a product backlog, set goals and assign tasks to assure that we met the deadline and that all team members knew their responsibilities.

Microsoft Visual Studio 2022 - <https://developer.android.com/studio>

Android Studio was the main IDE used in the development of the front-end of the application.

Unity - <https://developer.yandroid.com/studio>

Android Studio was the main IDE used in the development of the front-end of the application.

Krita - <https://krita.org/en/> 

Krita was used to design and develop the icon and image assets for the application.

Rider - <https://www.jetbrains.com/rider/> 

IDE for developing applications in C#.

**Additional Software Components**

# **References**
- https://https://github.com/Grana-Word-Game
- “FBLA-PBL.” *FBLA-PBL*, [www.fbla-pbl.org/](http://www.fbla-pbl.org/).
- <https://www.fbla-pbl.org/fbla/competitive-events/>
- https://git.vinniehat.com/Grana/Grana
