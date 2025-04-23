This section explains the different components of the code, what they are and how they relate to each other.

# Menu

**Files**:
- main.cpp
    - **Class/Namespace**: N/A
    - **Purpose**: To provide the starting point of the program. Sets up the environment for the program and then opens the main window.
    - **Uses**: 
        - mainwindow.h/.cpp - For creating the main window with the menu
- mainwindow.h/.cpp
    - **Class/Namespace**: MainWindow
    - **Purpose**: The main class of the program, provides the "glue" that holds the program together. It contains the code for displaying the menu and leaderboard. Serves as the launching point for all the games. 
    - **Uses**:
        - leaderboardhandler.h/.cpp - For managing the leaderboard scores
        - TriviaGame.qml, GuessTheLogoGame.qml, TetroosGame.qml, HopperGame.qml, PongGame.qml, MazeGame.qml - For launching the games
        - cliparser.h/.cpp - For getting the filepath and determining if the games should be opened in separate windows
        - clickdetector.h/.cpp - For detecting if the leaderboard has been clicked
        - utilities.h/.cpp - For choosing which QML file to open when a game is clicked
        - bgwidget.h/.cpp - For the scrolling background on the menu
        - debuglabel.h/.cpp - For the secret debug label
- leaderboardhandler.h/.cpp
    - **Class/Namespace**:
    - **Purpose**:
    - **Uses**:
- debuglabel.h/.cpp
    - **Class/Namespace**:
    - **Purpose**:
    - **Uses**:
- clickdetector.h/.cpp
    - **Class/Namespace**:
    - **Purpose**:
    - **Uses**:
- bgwidget.h/.cpp
    - **Class/Namespace**:
    - **Purpose**:
    - **Uses**:

# Controllers

**Files**:
- triviacontroller.h/.cpp
    - **Class/Namespace**: Part of the trivia game.
    - **Purpose**: The .h file is a class which loads the trivia question data from the filesystem. The CPP file loads those questions into a question struct, which is then stored in questionVec. This displays them in a UI to the user.
    - **Uses**: 
        -rapidcsv.h - Used for getting the questions from the question bank file.
        -utilities.h - General file used for error messages, can be used across any game.
- guessthelogocontroller.h/.cpp
    - **Class/Namespace**: Part of the Guess the Logo Game.
    - **Purpose**: This .h file is a class which receives a random logo trivia question from the database. The CPP file then loads those questions into the question struct, along with the corresponding image.
    - **Uses**:

- tetrooscontroller.h/.cpp
    - **Class/Namespace**:
    - **Purpose**:
    - **Uses**:
- pongcontroller.h/.cpp
    - **Class/Namespace**:
    - **Purpose**:
    - **Uses**:
- mazecontroller.h/.cpp
    - **Class/Namespace**:
    - **Purpose**:
    - **Uses**:
- feedbackcontroller.h/.cpp
    - **Class/Namespace**:
    - **Purpose**:
    - **Uses**:

# Utilities

**Files**:
- utilities.h/.cpp
    - **Class/Namespace**:
    - **Purpose**:
    - **Uses**:
- rapidcsv.h
    - **Class/Namespace**:
    - **Purpose**:
    - **Uses**:
- profanitychecker.h/.cpp
    - **Class/Namespace**:
    - **Purpose**:
    - **Uses**:
- cliparser.h/.cpp
    - **Class/Namespace**:
    - **Purpose**:
    - **Uses**:
- threadworker.h
    - **Class/Namespace**:
    - **Purpose**:
    - **Uses**:
- flippedarray.h
    - **Class/Namespace**:
    - **Purpose**:
    - **Uses**:
- leaderboardtools.h
    - **Class/Namespace**:
    - **Purpose**:
    - **Uses**:
- imgqueue.h/.cpp
    - **Class/Namespace**:
    - **Purpose**:
    - **Uses**:

# QML
- MazeGame.qml
    - **Purpose**: Main game file for Maze.
    - **Uses**:
        - mazecontroller.h/.cpp - For controlling the game from C++
        - HomeBarBase.qml - For the home bar
        - GameOverBase.qml - For the game over screen
- Feedback.qml
    - **Purpose**: Currently not in use, used for the player to give feedback for the developers on what they think about the game.
    - **Uses**:
        - feedbackcontroller.h/.cpp - Used to receive the input text from the user and save it as feedback.
- GameOverBase.qml
    - **Purpose**: GameOverBase provides the "Game Over" screen for every game. It also displays the user's score and uploads it to the local leader-board.
    - **Uses**:
        - gameBase.qml - Uses both "questionscorrect" and "maxquestions" from gamebase.
- GuessTheLogoGame.qml
    - **Purpose**:  This qml file contains all of the code for the game "Guess The Logo", a trivia game based on Akron logos.
    - **Uses**: 
        - guessthelogocontroller - Randomizes questions and retrieves the proper corresponding answers + images.
        - MenuBase.qml - For allowing the user to input their username.
        - HomeBarBase.qml - For the home bar
        - GameOverBase.qml - For the Game Over screen
- HomeBarBase.qml
    - **Purpose**: The **black bar at the bottom of the screen.** Displays the Username as well as an option for the user to return to the homescreen. Typically, it displays points as well.
    - **Uses**:
        - N/A
- HopperGame.qml
    - **Purpose**: Contains all of the code, files, and resources for the game codenamed "Zippy Hopper", officially known as "Zippy's Class Run".
     - **Uses**:
        - MenuBase.qml - For allowing the user to input their username 
        - HomeBarBase.qml - For the home bar
        - GameOverBase.qml - For the Game Over screen
- MenuBase.qml
    - **Purpose**:
    - **Uses**:
- PongGame.qml
    - **Purpose**:
    - **Uses**:
- PreviewBase.qml
    - **Purpose**:
    - **Uses**:
- TetroosBackgroundPiece.qml
    - **Purpose**:
    - **Uses**:
- TetroosGame.qml
    - **Purpose**:
    - **Uses**:
- TetroosPieceView.qml
    - **Purpose**:
    - **Uses**:
- TriviaGame.qml
    - **Purpose**:
    - **Uses**:
