Overview:

CampusBot is a smart AI chatbot built using Rasa, Flask, MySQL, and Google Gemini API to provide instant responses to student and staff queries.
It integrates structured college database information with intelligent natural language understanding to deliver accurate, context-aware answers.

Features:

Course & Faculty Search – Know available courses, departments, and faculty details
Library Search – Find books by subject, category, or availability (Mathematics, CSE, etc.)
Exam Schedules – Get upcoming exam dates and timings
Hostel Info – Hostel descriptions, capacity, and weekly mess menu
Campus Events & Holidays – Stay updated on cultural, academic events, and vacations
Locations & Timings – Find where facilities are and their open/close hours
Conversational AI – Uses Gemini + TF-IDF vector search for natural queries

Tech Stack:

Backend: Python, Flask, Rasa (custom actions)
Database: MySQL (college_db)
AI/NLP: Google Gemini API, TF-IDF, NLTK
Frontend: HTML, CSS, JavaScript (chat-style interface)
Data: library.csv (books), college_db.sql (schema dump)



How It Works

User Query → Preprocessing
Tokenized, stopwords removed (NLTK).

Domain Detection

If query has library/book keywords → searches library.csv.
If query has course/faculty/exam keywords → searches college_db.
Otherwise → uses vector search across all entries.

Vector Search (TF-IDF)
Converts DB text into vectors
Finds closest matches to query

Gemini API Enhancement
Formats retrieved raw data into human-like answers.


How to Run:
Terminal 1: rasa run actions
Terminal 2: rasa run --enable-api --cors "*" --port 5005
Terminal 3: python app.py