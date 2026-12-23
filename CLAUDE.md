# Project rules

## Commands

- Before you say you are done: python -m pytest -v && ruff check . && bandit -r clinics -q

## Decisions

- Each module in clinics/ has a matching file in tests/. Add new tests at the bottom, under YOUR TESTS comment.
- Clinics are in Iraq and Bangladesh. Do not assume Iraqi time zones or phone numbers.

## Limits

- patient_name and patient_phone are private. They must not appear in reports, CSV exports or logs.
- Ask before adding a new library or classes.
- If the spec leaves something open, ask me. Do not guess.
- If you find a bug outside your task, tell me. Do not fix it.
- Never change an existing test to make it pass.
