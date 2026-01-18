# Quiz Game

Simple command-line quiz written in Python. Prompts multiple-choice questions and shows a final score percentage.

## Requirements

- Python 3.8+

## Run
From the project folder (PowerShell or terminal):
python `Quiz%20game.py`
Consider renaming Quiz%20game.py to quiz_game.py (no spaces) and run:
python quiz_game.py

## Usage
Enter one of A, B, C, or D (case-insensitive) when prompted.
The script displays whether each answer is correct and prints the final score as a percentage.
Quick fixes & suggestions

Input validation: loop until a valid choice is entered (A/B/C/D) and strip whitespace.
Handle interrupts: catch KeyboardInterrupt to exit cleanly.

Ensure data consistency: len(questions), len(options), and len(answers) should match.
Consider computing score as round(score / len(questions) * 100) for clearer output.
Rename file to a safe filename like quiz_game.py.

## Troubleshooting
If nothing appears, confirm you run the script with the correct Python interpreter and that the terminal is focused.
If answers or options misalign, check the tuples in questions, options, and answers for order mistakes.

Contributing
Open issues or pull requests. Keep changes small and test on Windows.

## Install (Windows / PowerShell)

Create and activate a virtual environment:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate
pip install --upgrade pip


