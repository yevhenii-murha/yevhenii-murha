# Yevhenii Murha

**Python Backend Developer** · FastAPI · PostgreSQL · SQLAlchemy

I build web APIs and background services in Python. My main project, [Pagewatch](https://github.com/yevhenii-murha/pagewatch), monitors web pages and reports what changed.

## About me

My background is in computer engineering. I took my first web development courses in 2022 and focused on Python in 2026, moving from scripts and desktop tools to web applications and APIs.

Most of my recent work is with FastAPI and PostgreSQL. I like the parts users don't see: how jobs are scheduled, what happens when a request fails, and how to test it. I'm working towards a role as a Python backend developer.

## Tech stack

**Core**

![Python](https://img.shields.io/badge/Python-2F3B4A?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-2F3B4A?style=flat-square&logo=fastapi&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-2F3B4A?style=flat-square&logo=postgresql&logoColor=white)
![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-2F3B4A?style=flat-square&logo=sqlalchemy&logoColor=white)
![pytest](https://img.shields.io/badge/pytest-2F3B4A?style=flat-square&logo=pytest&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2F3B4A?style=flat-square&logo=docker&logoColor=white)
![Git](https://img.shields.io/badge/Git-2F3B4A?style=flat-square&logo=git&logoColor=white)

| Area | Technologies |
| --- | --- |
| Backend and APIs | FastAPI, Pydantic, asyncio, JWT authentication, REST APIs, Telegram Bot API |
| Databases | PostgreSQL, SQLAlchemy, Alembic, SQLite, SQL |
| Testing and CI | pytest, GitHub Actions, Ruff |
| Infrastructure | Docker, Docker Compose |
| Web pages | HTML, CSS, Jinja2, HTMX, Bootstrap |
| Used in small learning projects | Flask, Django, pandas, Streamlit, PyQt6, OpenCV |

## Featured project

### [Pagewatch](https://github.com/yevhenii-murha/pagewatch)

A web page change monitor for pages that offer no feed or notifications, such as a price, a schedule or a document. A background worker checks each page on a schedule, stores a line-by-line diff and can send a Telegram message.

[![A change detected by Pagewatch, shown as removed and added lines](https://raw.githubusercontent.com/yevhenii-murha/pagewatch/master/docs/screenshots/diff.png)](https://github.com/yevhenii-murha/pagewatch)

- **Background jobs:** PostgreSQL works as the job queue, and `FOR UPDATE SKIP LOCKED` lets several workers run in parallel
- **Reliability:** failed notifications are retried with increasing pauses, and a unique constraint prevents duplicates
- **Security:** private network addresses are rejected, and every redirect is checked again
- **Testing:** test functions, including integration tests on a real PostgreSQL database
- **CI:** linting, tests, a full migration up/down/up cycle and a Docker image build

**Built with:** FastAPI, async SQLAlchemy, PostgreSQL, Alembic, HTMX, pytest, Docker Compose, GitHub Actions

*Personal project, not publicly deployed. Built with the help of an AI coding assistant.*

## Learning projects

| Project | What it does | What I practised |
| --- | --- | --- |
| [Weather Stations API](https://github.com/yevhenii-murha/weather-stations-api) | Serves historical European temperature records as JSON | Flask routing, reading and filtering data with pandas |
| [Student Management System](https://github.com/yevhenii-murha/student-management-system) | Desktop app for adding, searching, editing and deleting records | PyQt6, object-oriented code, parameterized SQL |
| [To-Do App](https://github.com/yevhenii-murha/todo-app) | One to-do list with terminal, desktop and web interfaces | Sharing the same logic between several interfaces |

## Education

**National Aviation University**<br>
BSc, Computer Engineering · 2021 – 2025

## Courses and certificates

| Course | Issued by | Topics | Date |
| --- | --- | --- | --- |
| [The Complete SQL Bootcamp](https://www.udemy.com/certificate/UC-dac74644-edc1-45dc-9b78-78ded9517205/) | Udemy | SQL, PostgreSQL | Nov 2026 |
| [FastAPI - The Complete Course 2026](https://www.udemy.com/certificate/UC-c9c3892e-b3ed-4fe4-b505-b62b0f2d1726/) | Udemy | FastAPI, SQLAlchemy, authentication, pytest | Nov 2026 |
| [Python Mega Course](https://www.udemy.com/certificate/UC-bab9d909-f74d-4398-a178-a1150cb5ff00/) | Udemy | Python, OOP, web and desktop apps | Oct 2026 |
| [Programming with JavaScript](https://coursera.org/verify/BCDYAB88ZYZD) | Coursera (Meta) | JavaScript, unit testing with Jest | Sep 2022 |
| [Introduction to Front-End Development](https://coursera.org/verify/KWXPDNSNUCBT) | Coursera (Meta) | HTML, CSS, Bootstrap | Jul 2022 |

## Contact

[LinkedIn](https://www.linkedin.com/in/yevhenii-murha) · [Email](mailto:genuamurga42@gmail.com)
