# Claude College

Self-paced college courses taught by Claude, one repository per course. Each course repo holds its syllabus, homework, exams, gradebook and the transcripts of every class session.

## Courses

| Course | Status | Started | Final grade |
|---|---|---|---|
| [Calculus 1](https://github.com/ydnawizard/Calculus-1) | In progress | 2026-12-13 | — |

## How a course works

- **Syllabus:** each course's README lays out the day-by-day plan and the textbooks.
- **Class sessions:** Claude Code is opened in the course repo, and the session starts with "Day N". Claude teaches the lesson, checks the work and gives a short quiz.
- **Records:** homework goes in `homework/`, exams in `exams/` and scores in `grades/gradebook.md`. Transcripts are saved to `transcripts/` with `scripts/save-transcript.py`.
- **Grading:** homework 30%, quizzes 20%, midterm exams 25%, final exam 25%.

## Adding a course

1. Create a repo named after the course, using the same layout as Calculus 1.
2. Copy `.claude/settings.json` from Calculus 1, so class sessions run on Sonnet 5.5.
3. Add a row to the table above.
