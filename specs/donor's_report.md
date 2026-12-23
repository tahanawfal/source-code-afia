# Spec

## Goal

- Provide a correct report that give actual attendency number without revealing the private data.

## Context

- Code: clinics/donor_report.py. Appointment is defined in clinics/booking.py.
- Status is only "booked" or "cancelled". Nothing records who came.
- Patients have no ID.

## Behaviour

- Returns the number of different patients with at least one booked appointment in the month. example: Layla on 3 and 17 November -> 1 attendance
- Same patient = same patient_name and same patient_phone.
- Phones are compared in one format, use normalise_phone from reminders.py
- Capital letters in names: "layla hassan" the same as "Layla Hassan"
- people who booked but cancelled later counted as not attended
- Known gap: people who booked but did not come are counted too.

## Limits

- In clinics/, changes only wihtin donor_report.py and booking.py
- Add new tests in the end of tests/test_donor_report.py.
- Do not add a patient ID, a hash or an attendance column unless I tell you.

## Acceptance criteria

- the attendace is about 1900 patients in the last month across all clinics.
- no patient names or their phone numbers appear in the monthly CSV the donor recieve by email

## Checks

- Run: python -m pytest -v && ruff check . && bandit -r clinics -q
