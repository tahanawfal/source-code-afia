# Spec

## Goal

- Today the report counts appointments, not people: the donor was told 2,800 patients, but the clinics saw about 1,900. The CSV also sends patient names and phone numbers to the donor.
- After this change, the report counts different patients with a booking, and the CSV has no names or phone numbers.

## Context

- Code: clinics/donor_report.py. Appointment is defined in clinics/booking.py.
- Status is only "booked" or "cancelled". Nothing records who came.
- Patients have no ID.

## Behaviour

### patients_reached

- Returns the number of different patients with at least one booked appointment in the month.
- Same patient = same patient_name and same patient_phone.
- Phones are compared in one format: use normalise_phone from clinics/reminders.py. Do not change it.
- Capital letters in names do not matter.
- Cancelled appointments do not count.
- Known gap: people who booked but did not come are counted too.
- Known gap: normalise_phone gives local Bangladesh numbers the Iraqi code, so a patient saved as both 01712 345678 and +880 1712 345678 is counted twice. Do not fix it here.

### Examples

- Layla on 3 and 17 November -> 1
- Layla once, Omar once -> 2
- Omar books, then cancels -> 0
- Layla as 0750 123 4567 and +964 750 123 4567 -> 1
- "Layla Hassan" and "layla hassan", same phone -> 1
- Layla and her daughter share one phone -> 2

### monthly_report_csv

- Remove the patient_name and patient_phone columns completely. Do not leave them empty or masked.
- Columns, in this order: clinic, date, reason, status.

## Limits

- In clinics/, changes only within donor_report.py
- Add new tests in the end of tests/test_donor_report.py.
- Do not add a patient ID, a hash or an attendance column unless I tell you.

## Acceptance criteria

- [ ] All six examples pass as tests in tests/test_donor_report.py.
- [ ] A test shows that no patient name or phone appears anywhere in the CSV.
- [ ] The CSV header is exactly: clinic,date,reason,status
- [ ] The 14 existing tests still pass, unchanged.

## Checks

- Run: python -m pytest -v && ruff check . && bandit -r clinics -q
