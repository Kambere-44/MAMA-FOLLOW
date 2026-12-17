# MamaFollow – Pregnancy Care and Monitoring Website

**A modern, responsive and user-friendly web application for maternal health and pregnancy tracking.**  
*College Final-Year Project*

[![Live Demo](https://img.shields.io/badge/Live%20Demo-MamaFollow-pink)](https://mama-follow.onrender.com)

**Live application:** https://mama-follow.onrender.com

## 1. Project Overview

MamaFollow is an evidence-based pregnancy care and monitoring web application created to assist expectant mothers throughout the 40 weeks of gestation. The platform combines clinical due-date estimation using Naegele's Rule, developmental milestone tracking, personalized nutrition and safe-exercise guidance, clinical appointment management, and daily medication reminders in an intuitive, maternal-themed web interface.

> **Medical disclaimer:** MamaFollow is developed strictly for educational and informational support. It is not a replacement for professional medical advice, clinical diagnosis, or emergency obstetric care.

## 2. Application Screenshots

The following screenshots show the main pages and features of MamaFollow.

### 2.1 Home Page and Main Navigation

The home page introduces MamaFollow and provides quick access to due-date estimation, weekly tracking, nutrition, exercise, and reminders.

![MamaFollow Home Page and Main Navigation](screenshots/figure-4-1.png)

### 2.2 Pregnancy Due Date Calculator

Users enter the first day of the last menstrual period (LMP) and average cycle length to estimate the expected delivery date and view gestational age.

![Pregnancy Due Date Calculator and Estimation Results](screenshots/figure-4-2.png)

### 2.3 Pregnancy Week-by-Week Tracker

The tracker presents week-specific fetal development milestones, approximate size information, common maternal changes, and suggested actions.

![Pregnancy Week-by-Week Tracker](screenshots/figure-4-3.png)

### 2.4 Daily Meal Reminders and Alarm Management

Users can create and manage scheduled meal prompts and view a sample daily meal schedule.

![Daily Meal Reminders and Alarm Management](screenshots/figure-4-4.png)

### 2.5 Pregnancy Nutrition and Hydration Guide

The nutrition guide presents trimester-related nutrient information, hydration tracking, and examples of foods to avoid or handle carefully during pregnancy.

![Pregnancy Nutrition and Hydration Guide](screenshots/figure-4-5.png)

### 2.6 Safe Pregnancy Exercise and Kegel Guide

The exercise guide provides trimester-based low-impact activity suggestions, a Kegel exercise trainer, and warning signs that indicate exercise should stop and medical advice may be needed.

![Safe Pregnancy Exercise and Kegel Guide](screenshots/figure-4-6.png)

### 2.7 Pregnancy Danger Signs and Emergency Guide

The emergency guide highlights pregnancy danger signs, explains when urgent medical attention is needed, and presents emergency contacts and a hospital go-bag checklist.

![Pregnancy Danger Signs and Emergency Guide](screenshots/figure-4-7.png)

### 2.8 Doctor Appointment Reminders and Scheduling

The appointment page displays upcoming and completed prenatal visits and provides controls for scheduling, completing, reopening, or deleting appointment records.

![Doctor Appointment Reminders and Scheduling](screenshots/figure-4-8.png)

### 2.9 Daily Medicine and Supplement Reminders

The medicine page displays medication and supplement reminders, scheduled times, instructions, and controls for marking doses as taken or removing entries.

![Daily Medicine and Supplement Reminders](screenshots/figure-4-9.png)

### 2.10 Contact Support and Frequently Asked Questions

The support page provides a message form and frequently asked questions, with access to the MamaFollow AI assistant.

![Contact Support and Frequently Asked Questions](screenshots/figure-4-10.png)

### 2.11 Pregnancy Health, Sleep, and Symptom Management

The wellness page offers educational guidance on sleep, emotional well-being, and common pregnancy discomforts, with suggested self-care strategies.

![Pregnancy Health, Sleep, and Symptom Management](screenshots/figure-4-11.png)

## 3. Key Modules and Features

- **Home page and maternal dashboard:** Welcome banner, quick due-date estimator, feature highlights, and pregnancy progress widget.
- **Due-date calculator (Naegele's Rule):** Calculates the Estimated Due Date (EDD), estimated conception date, trimester classification, and days remaining using the LMP and menstrual cycle length.
- **40-week interactive pregnancy tracker:** Week-by-week fetal development milestones, fruit and vegetable size comparisons, expected maternal symptoms and body changes, and weekly action checklists.
- **Nutrition and hydration guide:** Trimester-specific information about folic acid, iron, calcium, Omega-3 DHA, and vitamin D; food-safety guidance; and an interactive eight-glass daily water tracker with local-storage persistence.
- **Exercise and Kegel guide:** Trimester-based low-impact exercise recommendations, contraindications, warning signs, and an animated pelvic-floor trainer with visual indicators and audio cues.
- **Health tips and symptom relief:** Educational guidance on sleep, morning sickness, heartburn, backache, leg cramps, mental health, and mindfulness.
- **Doctor appointment reminders:** Add, view, complete, and delete obstetrician visits and ultrasound scans, with a standard prenatal visit timeline.
- **Medicine and supplement reminders:** Daily reminders for prenatal vitamins, iron, and calcium, including one-tap “Mark Taken Today” tracking with timestamps.
- **User authentication and profile:** Registration, login, session management, Werkzeug password hashing, gestational progress, and emergency contacts.
- **Emergency information:** Danger-sign checklist, emergency hotline directory, and hospital go-bag checklist.
- **MamaFollow AI chatbot:** Floating assistant for educational pregnancy guidance, powered by Google GenAI (Gemini 2.5 Flash) with a clinical Knowledge Engine fallback. Includes emergency red-flag detection, refusal to prescribe medication, and educational disclaimers.
- **Smart meal chatbot (`/meal-chat`):** Generates five-meal daily plans based on trimester, pregnancy week, food preferences, allergies, dietary restrictions, and stated medical conditions. Users can add suggested meals to reminders.
- **Daily meal reminders and alarm engine (`/reminders`):** Create, edit, delete, and activate meal reminders; browser notifications; Web Audio API alarm chimes; ten-minute snooze; “Mark Eaten” tracking; and a recommended-schedule preset.
- **Contact and FAQ system:** Stores user inquiries in the database and provides an interactive FAQ accordion.

## 4. Technology Stack

| Layer | Technologies |
|---|---|
| Frontend | HTML5, CSS3, JavaScript (ES6+), Bootstrap 5.3, Font Awesome 6 |
| Backend | Python 3, Flask, Werkzeug security |
| Database | MySQL, with automatic SQLite fallback |
| AI assistant | Google GenAI (Gemini 2.5 Flash) and clinical Knowledge Engine fallback |
| Algorithms | Naegele's Rule, date-difference gestational calculator, trimester rule-based guidance |

## 5. Mathematical Algorithms

### 5.1 Naegele's Rule – Estimated Due Date

```text
Estimated Due Date (EDD) = LMP + 280 days
```

Cycle-length adjustment:

```text
EDD = LMP + 280 days + (Cycle Length - 28 days)
```

### 5.2 Estimated Conception Date

```text
Estimated Conception Date = LMP + 14 days
```

### 5.3 Current Gestational Age

```text
Days Pregnant = max(0, Today - LMP)
Current Week  = floor(Days Pregnant / 7) + 1
Current Day   = Days Pregnant mod 7
```

### 5.4 Gestational Progress

```text
Progress (%) = min(100, max(0, round((Days Pregnant / 280) * 100)))
```

## 6. Database Schema

The project includes the following main tables and fields:

- `users`: `id`, `name`, `email`, `password_hash`, `lmp_date`, `due_date`, `blood_group`, `emergency_contact_name`, `emergency_contact_phone`, `created_at`
- `appointments`: `id`, `user_id`, `doctor_name`, `clinic_hospital`, `appointment_date`, `appointment_time`, `reason`, `notes`, `is_completed`, `created_at`
- `medicine_reminders`: `id`, `user_id`, `medicine_name`, `dosage`, `frequency`, `reminder_time`, `instructions`, `is_active`, `last_taken_date`, `created_at`
- `meal_reminders`: `id`, `user_id`, `meal_name`, `meal_type`, `reminder_time`, `notes`, `is_active`, `created_at`
- `user_diet_preferences`: `id`, `user_id`, `trimester`, `pregnancy_week`, `dietary_preference`, `allergies`, `dietary_restrictions`, `foods_usually_eaten`, `medical_conditions`, `updated_at`
- `contact_messages`: `id`, `name`, `email`, `phone`, `subject`, `message`, `status`, `created_at`
- `pregnancy_logs`: `id`, `user_id`, `week_number`, `weight_kg`, `blood_pressure`, `mood`, `symptoms`, `log_date`, `created_at`

## 7. How to Run the Project Locally

### Step 1: Install dependencies

```bash
pip install -r requirements.txt
```

Run this command from the project root directory (the directory containing `app.py` and `requirements.txt`).

### Step 2: Configure the database

**Option A – MySQL (recommended for production):** Start your local MySQL server using XAMPP, WAMP, or MySQL Server. The application is configured to connect to the `mamacare_db` database on `localhost:3306` with the `root` user. Confirm your local configuration before running the application.

**Option B – SQLite fallback:** If MySQL is unavailable or credentials are not configured, the application can automatically create and initialize `database/mamacare.db` using its SQLite fallback.

### Step 3: Start the Flask application

```bash
python app.py
```

Open your browser and visit:

```text
http://127.0.0.1:5000
```

### Demo account

The project README previously listed the following account for viva/testing. Use it only if the account is still enabled in your current deployment:

- **Email:** `sarah@example.com`
- **Password:** `password123`

## 8. College Viva Voce – Sample Questions and Answers

**Q1. What is the main objective of MamaFollow?**  
To provide expectant mothers with an accessible, clinically informed web platform to calculate due dates, monitor 40 weeks of fetal growth, access nutrition and exercise guidance, and manage medical appointments and daily medications.

**Q2. How does Naegele's Rule calculate the pregnancy due date?**  
It adds 280 days (40 weeks) to the first day of the mother's Last Menstrual Period (LMP), with an adjustment for menstrual cycle lengths that differ from 28 days.

**Q3. How are passwords stored securely in MamaFollow?**  
Passwords are not stored in plain text. They are hashed using the supported Werkzeug security methods, such as `scrypt` or `pbkdf2:sha256`.

**Q4. How does the application handle database portability?**  
The project uses a database manager that targets MySQL and can fall back to SQLite when MySQL is unavailable, supporting local setup and evaluation.

---

**Project:** MamaFollow – Pregnancy Care and Monitoring Website  
**Live demo:** https://mama-follow.onrender.com
