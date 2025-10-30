Number Guesser Game

This is a responsive implementation of the classic "Guess the Number" game. It is delivered as a single, self-contained HTML file, including all markup, styling, JavaScript logic, and a dedicated unit test suite.

Technical & Design Overview

Core Technology: HTML5, Vanilla JavaScript, and Tailwind CSS (loaded via CDN).

Design Choice: The user interface utilizes a modern Claymorphism aesthetic, characterized by soft, rounded elements and subtle box shadows to create a tactile, three-dimensional look.

Structure: All game logic and testing functions are kept in the same script block for single-file deployment.

🕹️ How to Use

1. Game Flow

Select Difficulty: Choose between Easy (10 attempts), Medium (7 attempts), or Hard (5 attempts).

Submit Guess: Enter an integer between 1 and 100.

Receive Feedback: The game provides "Too High" or "Too Low" feedback, decrementing the attempts counter.

Reset: The "Change Difficulty" button resets the entire game state, returning the user to the selection screen.

2. Unit Test Suite

The file includes a separate testing section to validate the core game logic:

Click the "Run Unit Tests" button at the bottom of the page.

Results will be displayed below the button, and detailed pass/fail logs are output to the browser's Developer Console (F12).

The tests confirm the integrity of the generateSecretNumber() and checkGuess() functions across various inputs and boundaries.

Key Features

Feature

Notes

Logic Validation

Includes an in-browser unit test suite that runs against the core logic functions (e.g., number generation, guess checking).

Input Handling

Implements numerical input validation. Invalid or out-of-range input triggers a shake animation but does not consume a guess attempt.

Game State Control

Difficulty selection directly sets the number of allowed attempts (maxAttempts). The game correctly handles win, loss, and restart states.

Responsive Design

The Claymorphism card layout adapts fully to mobile, tablet, and desktop viewport sizes.