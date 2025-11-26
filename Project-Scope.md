# **COMP3607 - OBJECT ORIENTED PROGRAMMING 2 PROJECT**

## **PROJECT SCOPE:** 
The scope of this project is to design, implement and test and document a multi-player, turn-based Jeopardy game application using Java. The application should run locally on one device while supporting 1-4 players in a game. The system must read questions, answer options, correct answers, categories and values from a resource file of type XML, JSON or CSV. It is also responsible for managing gameplay, including user interactions, scoring and producing a summary report and a process mining event log.

The project demonstrates the application of Object-Oriented Design and SOLID principles through the implementation of three design patterns, namely Strategy, Observer and Template. 

### Functional Scope:
1. The system loads data from a CSV, JSON or XML file. 
2. The system parses and stores the loaded data (question items).
3. The system supports 1-4 players and accepts each player's name.
4. The system manages player turns based on the order in which they were added to the game.
5. The system enables players to select a category and value for the question they would like to answer.
6. The system prevents previously answered questions from being reselected. 
7. The system presents the selected question to the player along with answer options, and accepts an answer, evaluates whether it is correct or not, and adjusts the score to suit. 
8. The system automatically ends the game when all questions are answered or the player quits.
9. The system generates a summary report containing final scores and a recollection of each turn.
10. The system automatically records every user interaction with the application in a CSV file. 


### Design and Technical Scope:
1. The system must demonstrate at least three design patterns. (Strategy, Observer, Template)
2. All SOLID principles must be applied in the design.
3. JUnit tests for parsing, gameplay, scoring, reporting and logging must be included. 
4. The system must be built using Maven with a clear directory structure.

### Exclusions:
1. The system does not support online multiplayer.
2. The system does not include a GUI interface.
3. The system does not support multiple games being played simultaneously.

### Constraints:
1. The computer's java version must be compatible with the system's.

### Assumptions:
1. Assume the input files are well-formatted, valid, and contains all fields required by the system. 
2. Assume file contents do not contain incorrect data.
3. Assume a player only types "quit" to end the entire game.
4. If a player enters an invalid category or value, the game moves on to the next player.