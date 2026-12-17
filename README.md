Smart Group-Photo Attendance Management System


📌 Overview

A full-stack web application built with React, TypeScript, and Supabase that automates classroom attendance tracking from group photographs. The platform supports student registration, group photo validation, cloud edge-function processing, relational database logging, attendance history, and one-click CSV report exports.

🛠️ Tech Stack

• Frontend: React, TypeScript, Vite, Tailwind CSS, React Router (/, /register, /students, /mark-attendance, /results/:id, /history, /statistics)
• Backend & Database: Supabase (PostgreSQL, Edge Functions)
• Features: Image validation (JPG/PNG, max 16 MB), Base64 image processing, relational attendance logs (attendance_records & attendance_entries), automated CSV export

⚙️ System Architecture & Workflow

1. Student Enrollment (/register & /students): Stores registered student names, registration numbers, and reference profiles.
2. Group Photo Upload & Validation (/mark-attendance): Validates uploaded classroom group photos (format & 16 MB size limit) and encodes them to Base64.
3. Edge Function Processing: Invokes the face-recognition Supabase Edge Function to analyze the group photo and classify registered students as present or absent.
4. Relational Database Logging: Inserts session metadata into attendance_records and links individual student statuses in attendance_entries via foreign-key constraints.
5. Analytics & CSV Export (/results/:id, /history, /statistics): Visualizes attendance trends and generates downloadable .csv attendance sheets.
