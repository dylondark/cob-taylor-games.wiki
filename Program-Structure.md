This section explains the different components of the code, what they are and how they relate to each other.

# Menu

**Files**:
- main.cpp
    - **Class**: N/A
    - **Purpose**: To provide the starting point of the program. Sets up the environment for the program and then opens the main window.
    - **Uses**: 
        - mainwindow.h/.cpp - For creating the main window with the menu
- mainwindow.h/.cpp
    - **Class**: MainWindow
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
    - **Class**:
    - **Purpose**:
    - **Uses**:
- debuglabel.h/.cpp
    - **Class**:
    - **Purpose**:
    - **Uses**:
- clickdetector.h/.cpp
    - **Class**:
    - **Purpose**:
    - **Uses**:
- bgwidget.h/.cpp
    - **Class**:
    - **Purpose**:
    - **Uses**:

# Controllers

**Files**:
- triviacontroller.h/.cpp
    - **Class**:
    - **Purpose**:
    - **Uses**:
- guessthelogocontroller.h/.cpp
    - **Class**:
    - **Purpose**:
    - **Uses**:
- tetrooscontroller.h/.cpp
    - **Class**:
    - **Purpose**:
    - **Uses**:
- pongcontroller.h/.cpp
    - **Class**:
    - **Purpose**:
    - **Uses**:
- mazecontroller.h/.cpp
    - **Class**:
    - **Purpose**:
    - **Uses**:
- feedbackcontroller.h/.cpp
    - **Class**:
    - **Purpose**:
    - **Uses**:

# Utilities

**Files**:
- utilities.h/.cpp
    - **Class**:
    - **Purpose**:
    - **Uses**:
- rapidcsv.h
    - **Class**:
    - **Purpose**:
    - **Uses**:
- profanitychecker.h/.cpp
    - **Class**:
    - **Purpose**:
    - **Uses**:
- cliparser.h/.cpp
    - **Class**:
    - **Purpose**:
    - **Uses**:
- threadworker.h
    - **Class**:
    - **Purpose**:
    - **Uses**:
- flippedarray.h
    - **Class**:
    - **Purpose**:
    - **Uses**:
- leaderboardtools.h
    - **Class**:
    - **Purpose**:
    - **Uses**:
- imgqueue.h/.cpp
    - **Class**:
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
    - **Purpose**:
    - **Uses**:
- GameOverBase.qml
    - **Purpose**:
    - **Uses**:
- GuessTheLogoGame.qml
    - **Purpose**:
    - **Uses**:
- HomeBarBase.qml
    - **Purpose**:
    - **Uses**:
- HopperGame.qml
    - **Purpose**:
    - **Uses**:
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
