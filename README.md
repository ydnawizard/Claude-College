# Claude College

Self-paced college courses taught by Claude, one repository per course. The course list and syllabi are at **https://ydnawizard.github.io/Claude-College/**; the course repos themselves are private. Each course repo holds its syllabus, homework, exams, gradebook and the transcripts of every class session.

## Courses

| Course | Status | Started | Final grade |
|---|---|---|---|
| [Calculus 1](https://github.com/ydnawizard/Calculus-1) | In progress (mastery-paced) | 2026-12-13 | — |
| [Physics 1](https://github.com/ydnawizard/Physics-1) | In progress (mastery-paced), Unit 1 | 2026-12-15 | — |
| [Music Theory](https://github.com/ydnawizard/Music-Theory) | In progress (mastery-paced) | 2026-12-15 | — |
| [Linear Algebra](https://github.com/ydnawizard/Linear-Algebra) | In progress (mastery-paced) | 2026-12-31 | — |
| [Logophilia](https://github.com/ydnawizard/Logophilia) | Paused (since 2026-12-22) | 2026-12-16 | Not graded |
| [Memory Training](https://github.com/ydnawizard/Memory-Training) | In progress | 2026-12-15 | Not graded |

## Daily study plan

All five courses run on one daily itinerary (about 12 hours a day, weekends included, with a daily two-hour ice skating session), kept in the private [Study-Plan](https://github.com/ydnawizard/Study-Plan) repo. Claude writes each day's specific tasks from the previous day's results.

## How a course works

- **Syllabus:** each course's README lays out the day-by-day plan and the textbooks.
- **Class sessions:** Claude Code is opened in the course repo, and the session starts with "Day N". Claude teaches the lesson, checks the work and gives a short quiz. Calculus, Physics, Music Theory and Linear Algebra are mastery-paced (85% on a unit test to move on); Memory Training runs about 30 days, repeating a week when a technique isn't working yet.
- **Records:** homework goes in `homework/`, exams in `exams/` and scores in `grades/gradebook.md`. Transcripts are saved to `transcripts/` with `scripts/save-transcript.py`.
- **Grading:** homework 30%, quizzes 20%, midterm exams 25%, final exam 25%.

## Adding a course

1. Create a repo named after the course, using the same layout as Calculus 1.
2. Copy `.claude/settings.json` from Calculus 1, so class sessions run on Sonnet 5.5.
3. Add a row to the table above.
4. Add the course to `COURSES` in `index.html`, the GitHub Pages site. Keep each course's `day` and `status` there up to date after class days. The site is public, so it never shows grades, answers or transcripts.
