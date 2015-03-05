Singapore University of Technology and Design.  
50.003 Elements of Software Construction (Spring 2015).  

## Welcome to the Game99-AndroidLibrary wiki! ##

**Introduction**  
This is a 50.003 Elements of Software Construction SUTD Project. We are tasked to build a Multi-client android game and to apply concepts about concurrency taught in class to solve real time problems.  
  
The name of the Game is called Game99. It is a enhanced version of the game "Lights Out" with added features.  
  
**Game Framework**  
The framework for the game is from http://www.kilobolt.com/unit-4-android-game-development.html. All credits goes to James Cho, author of the game development tutorial.  

**File Packages**  
1. com.init.framework: This package contains all basic interfaces that is assumed to be needed to be taken care of for a fully functional game.  
2. com.init.framework.implementation: This package contains all implementation of interfaces from com.init.framework.  
3. com.init.framework.Game99_AndroidLibrary: This package contains all user implementations for the game.

**High level Game Life cycle**  
1. Entire game runs on only one Activity. Main Activity is set to NNGame.java.  
2. NNGame.java extends AndroidGames which calls the onCreate() method for the Android Activity. The onCreate() method initializes all framework implementation, defines all basic information such as screen dimensions. NNGame calls and sets the current screen to the first Game Screen.  
3. Screen rendering will be done by AndroidFastRenderView.java hence we do not need to concern ourselves with content rendering details.  
4. AndroidFastRenderView will repeatedly call the updated and paint method of the current screen.  

**Naming Conventions**  
Screen Classes: Screen(*Alphabet*)_*ScreenName*  
|| Alphabets is the count of which screen comes after another. Assuming there is a life cycle for all screens in the package.  
|| ScreenName is the name assigned to the screen to differentiate between different screens.  
Object Classes: Object_*ObjectName*  
|| ObjectName: Name of the object.  