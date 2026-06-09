# Hangman Game in Python

## Overview

This project is a simple text-based Hangman Game developed in Python. The player must guess a hidden programming-related word one letter at a time before running out of lives.

The game randomly selects a word from a predefined list and displays blanks representing each letter. Correct guesses reveal letters in the word, while incorrect guesses progressively draw the hangman figure. The player wins by revealing all letters before exhausting the maximum number of allowed incorrect guesses.

This project demonstrates fundamental Python programming concepts including object-oriented programming, loops, conditionals, string manipulation, lists, sets, input validation, and randomization.

---

## Features

### Random Word Selection

* Randomly selects a secret word from a predefined word bank.
* Ensures a different gameplay experience each time.

### Input Validation

* Accepts only alphabetical characters.
* Prevents duplicate guesses.
* Provides user-friendly error messages.

### Hangman Visualization

* Displays ASCII-art hangman stages.
* Updates visual representation after each incorrect guess.

### Win/Loss Detection

* Detects when the player successfully guesses the word.
* Ends the game when the maximum number of incorrect guesses is reached.

### Replay Option

* Allows the player to start a new game without restarting the program.

---

## Programming Words Used

The game uses the following predefined programming-related words:

* PYTHON
* CODE
* LIST
* LOOP
* CLASS

---

## Technologies Used

* Python 3
* Object-Oriented Programming (OOP)
* Random Module
* Lists
* Sets
* Loops
* Conditional Statements
* Console Input/Output

---

## Project Structure

```text
hangman-game-python/
│
├── hangman.py
├── README.md
├── requirements.txt
├── .gitignore
└── LICENSE
```

---

## How to Run

### Step 1: Clone the Repository

```bash
git clone https://github.com/your-username/hangman-game-python.git
```

### Step 2: Navigate to the Project Folder

```bash
cd hangman-game-python
```

### Step 3: Run the Program

```bash
python hangman.py
```

---

## Sample Gameplay

```text
HANGMAN GAME
=========================
Guess the programming word!

Word: _ _ _ _
Enter a letter: C

'C' is in the word!

Word: C _ _ _
Enter a letter: X

'X' not in word!

Lives left: 5
```

---

## Learning Outcomes

This project helped in understanding:

* Object-Oriented Programming concepts
* Class creation and object management
* Random word generation
* Input validation techniques
* Game state management
* Console-based application development
* Python data structures (lists and sets)

---

## Future Improvements

Possible future enhancements include:

* Difficulty levels
* Larger word database
* Score tracking system
* Hints feature
* Category-based words
* GUI version using Tkinter or PyQt
* Leaderboard functionality

---

## Author

**Shubham Singh Tomar**

Python Developer | Software Engineering Enthusiast

GitHub: https://github.com/Shubham-0082

---

## License

This project is licensed under the MIT License.

---

## Acknowledgements

This project was created as part of Python programming practice to strengthen understanding of core programming concepts and object-oriented design.
