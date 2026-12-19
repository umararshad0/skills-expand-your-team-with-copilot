# Expand your team with Copilot

<img src="https://octodex.github.com/images/Professortocat_v2.png" align="right" height="200px" />

Hey umararshad0!

Mona here. I'm done preparing your exercise. Hope you enjoy! 💚

Remember, it's self-paced so feel free to take a break! ☕️

[![](https://img.shields.io/badge/Go%20to%20Exercise-%E2%86%92-1f883d?style=for-the-badge&logo=github&labelColor=197935)](https://github.com/umararshad0/skills-expand-your-team-with-copilot/issues/1)

## Mergington High School Activities

This repository contains a FastAPI and JavaScript website for browsing and managing Mergington High School extracurricular activities.

### Features

- Browse activities and filter by category, day, and time.
- Filter activities by Beginner, Intermediate, or Advanced difficulty.
- Switch between light and dark themes.
- Sign up and unregister students with teacher authentication.
- Search the activity catalog.
- Customize Copilot for repository-specific tasks.

### Manga Maniacs

The activities catalog includes a Manga Maniacs club:

- **Description:** Unleash your imagination with epic manga adventures, unforgettable heroes, and creative stories that leap off the page.
- **Schedule:** Tuesdays, 5:00 PM - 6:30 PM
- **Maximum attendance:** 25 students

### Development

Install the Python dependencies and start the local web application:

```bash
pip install -r src/requirements.txt
python -m uvicorn src.app:app --host 0.0.0.0 --port 8000
```

Open `http://localhost:8000` for the website and `http://localhost:8000/docs` for the API documentation.

See [Development Guide](docs/how-to-develop.md) for complete setup and debugging instructions.

