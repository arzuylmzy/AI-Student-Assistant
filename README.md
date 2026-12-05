
# Student AI Assistant — Stage 2 (Medium)

## Introduction

This project is a personalized AI student assistant developed
for the Introduction to AI and Data Engineering course.

The assistant uses a local Qwen3:4b language model through
Ollama and Python functions to manage a university student's
weekly timetable and daily tasks.

## Features

- Personalized weekly timetable
- Date and class information
- Automatic free time calculation
- Task creation, listing and removal
- Automatic task priority selection
- Weekend task restriction
- Persistent JSON task storage
- Tool error handling

## Personal Weekly Timetable

| Day | Time | Course |
|---|---|---|
| Monday | 10:00-12:00 | Physics I |
| Monday | 13:00-15:00 | Turkish Language I |
| Monday | 15:00-17:00 | Ataturk's Principles |
| Tuesday | 08:00-10:00 | Physics I |
| Tuesday | 13:00-15:00 | Introduction to AI |
| Wednesday | 08:00-12:00 | Programming I |
| Thursday | 08:00-12:00 | Mathematics I |
| Friday | 09:00-12:00 | Computer Fundamentals |
| Friday | 13:00-15:00 | English I |

## Completed Exercises

### Exercise 1 — Free Slots

The free_slots() function calculates available study
hours between 08:00 and 17:00 using timetable.json.

Example question:

    What are my free slots on Tuesday?

Expected result:

    Tuesday: 10:00-13:00, 15:00-17:00

### Exercise 2 — Task Priorities

Tasks support three priority levels.

HIGH:
- Mathematics I
- Physics I
- Programming I
- Computer Fundamentals
- Exams and project deadlines

NORMAL:
- Introduction to AI
- English I
- Turkish Language I
- History

LOW:
- Reading books for leisure
- Watching movies
- Non-urgent personal activities

The language model selects the appropriate priority
based on the system prompt. Priorities are saved in
tasks.json and displayed when tasks are listed.

Older tasks without a priority are displayed as NORMAL.

### Exercise 3 — Weekend Restriction

Tasks can only be added from Monday to Friday.

Requests for Saturday or Sunday return an error
without saving the task.

## Available Tools

| Tool | Description |
|---|---|
| today() | Returns today's and tomorrow's dates |
| get_classes() | Lists classes for a selected day |
| free_slots() | Calculates available study hours |
| add_task() | Saves a task with its priority |
| list_tasks() | Displays saved tasks and priorities |
| remove_task() | Removes a saved task |

## Technologies

- Python 3.12.10
- Ollama
- Qwen3:4b
- JSON
- Pytest

## Installation

Install Python 3.10 or newer and Ollama.

From the 02_medium directory, run:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
ollama pull qwen3:4b
```

## Running the Assistant

Make sure Ollama is running.

```bash
python agent.py
```

Enter a question after the You: prompt.
Press Enter on an empty line to exit.

## Example Questions

- What classes do I have on Wednesday?
- What are my free slots on Tuesday?
- Add a task to study Mathematics on Monday.
- Add a task to read a book on Wednesday.
- What do I have to do this week?
- Remove the Mathematics task.
- Add a task to study Programming on Saturday.

## Automated Tests

```bash
python -m pytest -v
```

| Test category | Result |
|---|---|
| Agent loop | PASSED |
| Date calculation | PASSED |
| Timetable validation | PASSED |
| Task management | PASSED |
| Invalid day validation | PASSED |
| Free slots | PASSED |
| High priority | PASSED |
| Low priority | PASSED |
| Invalid priority | PASSED |
| Weekend restriction | PASSED |

Final test results:

- Total: 10
- Passed: 10
- Failed: 0
- Success rate: 100%

## Conclusion

All three exercises in Stage 2 were completed successfully.
The student assistant was personalized using a real weekly
timetable and an academic priority system.

All ten automated tests passed.

The assistant runs locally without cloud APIs or API keys.

## Acknowledgements

This project is based on the original Agents Lab
Stage 2 starter code provided by the course instructor.

Original repository:
https://github.com/mustafagurbuz06/Agents_01.12.2026
