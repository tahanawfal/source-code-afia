# Spec

## Goal

- Provide a correct report that attendency number less than 2,800 of the last month, and without revealing the private data.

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

### monthly_report_csv

- Remove the patient_name and patient_phone columns completely. Do not leave them empty or masked.
- Columns, in this order: clinic, date, reason, status.

## Limits

- In clinics/, changes only wihtin donor_report.py
- Add new tests in the end of tests/test_donor_report.py.
- Do not add a patient ID, a hash or an attendance column unless I tell you.

## Acceptance criteria

- [ ] All six examples pass as tests in tests/test_donor_report.py.
- [ ] A test shows that no patient name or phone appears anywhere in the CSV.
- [ ] The CSV header is exactly: clinic,date,reason,status
- [ ] The 14 existing tests still pass, unchanged.

## Checks

- Run: python -m pytest -v && ruff check . && bandit -r clinics -q
