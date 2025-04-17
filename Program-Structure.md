This section explains the different components of the code, what they are and how they relate to each other.

# Menu

**Files**:
- main.cpp
    - **Class**: N/A
    - **Purpose**: To provide the starting point of the program.
    - **Uses**: mainwindow.h/.cpp (for creating the main window with the menu)
- mainwindow.h/.cpp
    - **Class**: MainWindow
    - **Purpose**: To contain the code for the menu. Facilitates launching games and displays the leaderboard.
    - **Uses**: leaderboardhandler.h/.cpp (for managing the leaderboard scores), TriviaGame.qml (for launching the game), GuessTheLogoGame.qml, TetroosGame.qml, HopperGame.qml, PongGame.qml, MazeGame.qml
- leaderboardhandler.h/.cpp
    - **Class**:
    - **Purpose**:
    - **Uses**:
- debuglabel.h/.cpp
- imgqueue.h/.cpp
- clickdetector.h/.cpp
- bgwidget.h/.cpp

# Controllers

**Files**:
- triviacontroller.h/.cpp
- guessthelogocontroller.h/.cpp
- tetrooscontroller.h/.cpp
- pongcontroller.h/.cpp
- mazecontroller.h/.cpp
- feedbackcontroller.h/.cpp

# Utilities

**Files**:
- utilities.h/.cpp
- rapidcsv.h
- profanitychecker.h/.cpp
- cliparser.h/.cpp
- threadworker.h
- flippedarray.h
- leaderboardtools.h

# QML
- CheckersGame.qml
- Feedback.qml
- GameOverBase.qml
- GuessTheLogoGame.qml
- HomeBarBase.qml
- HopperGame.qml
- MenuBase.qml
- PongGame.qml
- PreviewBase.qml
- TetroosBackgroundPiece.qml
- TetroosGame.qml
- TetroosPieceView.qml
- TriviaGame.qml
