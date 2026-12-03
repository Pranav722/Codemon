# Codemon

Codemon is a Flask-based coding education prototype. It combines programming lessons with debugging, code-patching, memory-card challenges, a browser terminal interface, and a leaderboard.

## Explore the project

- [Flask application](Codemon-main/App/) contains routes, account and challenge models, and interface templates.
- [Lesson and game templates](Codemon-main/App/templates/) implement the learner-facing screens.
- [Browser terminal](Codemon-main/terminal_final/) contains the standalone terminal interface and its assets.

## Run locally

Activate a Python virtual environment, then run these commands from the repository root.

~~~bash
cd Codemon-main
python -m pip install -r requirements.txt
python run.py
~~~

Open [the local application](http://localhost:5000). The Flask entry point initializes the SQLite database and starts the development server.
