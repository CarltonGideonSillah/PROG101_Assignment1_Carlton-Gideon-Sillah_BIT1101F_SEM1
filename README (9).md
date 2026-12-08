# PROG101 Assignment 1: Clinic Queue and Appointment System

**Module:** PROG101 Principles of Programming Logic and Design
**University:** Limkokwing University of Creative Technology, Sierra Leone
**Assignment:** Designing Logical Solutions for Sierra Leone Community Challenges
**Student:** [Student Name] ([Student ID])
**Examiner:** Elijah Fullah

---

## About the Project

Many public clinics in Sierra Leone are overcrowded. Patients wait for hours with no clear queue, urgent cases can be delayed, and staff cannot easily plan how many patients they can see in a day.

This project is a **logical design** (no source code) for a **Clinic Queue and Appointment System**. It shows how the system should work using algorithms, pseudocode, a flowchart and modular design.

## What the System Does

- Asks whether the patient is new and records the name and age of new patients
- Checks whether the case is an **emergency**
- Moves emergency patients to the front of the queue and alerts the doctor
- Books a limited number of **daily appointment slots** for other patients
- Gives each booked patient a **queue number**
- Tells patients when **no slots are left** for the day
- Keeps running until the clinic closes

## Programming Logic Used

| Concept | Where it is used |
|---|---|
| Variables and data types | Integer, String and Boolean variables (slots, queue number, name, age, flags) |
| Constants | `maxslots` (daily appointment limit) |
| Decision structures | New or returning patient, emergency check, slot available |
| Boolean logic | `isNew`, `isEmergency`, `clinicOpen` |
| Repetition | Main loop runs while the clinic is open |
| Modules and functions | `RegisterPatient`, `TriagePatient`, `BookAppointment` (in the pseudocode) |
| Problem decomposition | Registration, triage, booking and queue numbering handled separately |

## Repository Contents

| File | Description |
|---|---|
| `PROG101_Assignment1_Report.docx` | Full report (rationale, algorithm, pseudocode, flowcharts, expected outputs) |
| `PROG101_ClinicQueue.fprg` | Flowchart made and tested in Flowgorithm |
| `Flowchart.png` | Exported image of the flowchart |
| `Pseudocode.txt` | Pseudocode for the system |
| `README.md` | This file |

## How to View the Flowchart

1. Download and install [Flowgorithm](http://www.flowgorithm.org/) (free).
2. Open `PROG101_ClinicQueue.fprg`.
3. Click **Run** to test the flowchart and follow the prompts in the console.

## Sample Scenarios

1. **New patient, slot available:** the patient is registered, booked, and given a queue number.
2. **Emergency patient:** the emergency message is shown and no appointment slot is used.
3. **No slots left:** the patient is told to come back tomorrow.

## Sustainable Development Goals

- **SDG 3:** Good Health and Well-being
- **SDG 10:** Reduced Inequalities

## Open Source and Digital Public Goods

This design is shared openly so that any clinic, student or developer can read it, reuse it and improve it. Possible contributions include text message reminders, translation into Krio and other local languages, and extra triage rules suggested by health workers.
