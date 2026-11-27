# School Management System (RFID)

An RFID-based school management system for universities and colleges. Every student has an ID card with an RFID chip, used at the campus gate, in class and during exams.

## Features
- **Gate fee check:** students scan their card daily. The gate device shows the amount paid, the amount left and the fee status, with 1 beep + green light (OK) or 2 beeps + red light (not OK). Forgotten cards can be checked by matricule on a keypad.
- **Fee status from installments:** each level and speciality has a fee plan with installments and due dates. The status updates automatically as due dates pass.
- **Class attendance:** one device per class. The delegate opens the session (course and lecturer from a list, date from the device clock); students tap their cards; the lecturer corrects forgotten cards and closes the session.
- **Exam eligibility:** in exam mode, devices check that all installments due are paid and that attendance in the course is at least 75%, and show the reason when a student is not eligible. Admins can override last-minute cases, with every override logged.
- **Admin web and mobile app:** student profiles (level, speciality, fee status, attendance per course, days on campus), Excel import of students and payments, card registration, device management, alerts for card lending, and reports.
- **Offline-first devices:** devices store records locally and sync both ways with the server.

## Tech stack
| Part | Technology |
|---|---|
| Devices | ESP32, RC522 RFID reader, LCD, keypad, buzzer, LEDs, DS3231 RTC |
| Backend | Python, Flask, REST API |
| Database | MySQL |
| Admin app | Flutter (web and mobile) |
| Deployment | Docker, VPS, HTTPS |

## Project status
In development.
