# make-the-link-quiz
Java console quiz game where players guess the connection between words, with progressive clues, scoring, and custom question sets.

# Make-The-Link Quiz

A Java-based console quiz game where players try to guess the connection between a series of words. The game provides progressive clues and awards more points for correct answers given in fewer attempts.

## Overview

Make-The-Link Quiz is a procedural Java application developed as part of a first-year Computer Science assessed exercise.

The program allows users to play quizzes using saved question sets or create their own custom question sets, which can be saved to text files and loaded for future games.

## Features

- **Interactive Quiz Gameplay** – Guess the connection between a series of clue words.
- **Progressive Clues** – Additional clues are revealed after incorrect guesses.
- **Scoring System** – Start with 16 points per question, with points halved after each incorrect attempt.
- **Randomised Questions** – Questions are selected randomly without repetition within a quiz session.
- **Custom Question Sets** – Create quizzes with your own topics, answers and clues.
- **File Handling** – Save and load question sets using text files.
- **Input Validation** – Handles invalid inputs and checks question files for missing or invalid data.
- **Structured Java Code** – Uses methods, arrays, loops and a question record class to organise the program.

## Technologies

- Java
- Console-based user interaction
- File I/O
- Arrays and loops
- Procedural programming
- Record-style data structures

## How to Run

### Requirements

- Java Development Kit (JDK)
- A terminal or command prompt

### Compilation

Clone the repository and navigate to the project directory.

Compile the Java source file:

```bash
javac makeTheLinkQuiz.java
```

Run the program:

```bash
java makeTheLinkQuiz
```

## How to Play

1. Launch the program.
2. Choose whether to play an existing question set or create a new one.
3. Enter a quiz topic when prompted.
4. Guess the connection between the displayed clue words.
5. Receive additional clues after incorrect guesses.
6. Try to solve each question in as few attempts as possible to maximise your score.

## Question Set Format

Question sets are stored as text files and contain:

- The topic name
- The number of questions
- The answer to each question
- Six clue words per question

The program reads these files to construct the question data used during gameplay.

## Project Background

This project was developed as part of a first-year university Computer Science assessed exercise. It demonstrates the application of fundamental Java programming concepts, structured program design, data handling and input validation.

## Future Improvements

- Improve the quiz interface beyond the console.
- Add support for more flexible question formats.
- Introduce additional scoring and gameplay options.
- Develop a graphical user interface.

