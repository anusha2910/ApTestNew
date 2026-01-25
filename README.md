# Aptest - Online MCQ Test Platform

A comprehensive online MCQ (Multiple Choice Questions) test platform built with Python Flask. Designed for aptitude tests, logical reasoning, English grammar, and more.

## Features

### Admin Module
- Secure admin login with password hashing
- Admin dashboard with statistics
- Create, edit, and delete MCQ questions
- Bulk upload questions via CSV
- Question categorization by subject and difficulty

### Test-Taker Module
- Select test by subject and difficulty
- Configure number of questions and time limit
- One question per page with navigation
- Real-time countdown timer
- Auto-submit when time expires
- Save answers automatically

### Results Module
- Automatic score calculation
- Detailed performance breakdown
- Answer review with correct answers highlighted
- Score percentage and time tracking

## Subjects Available
- Aptitude
- Logical Reasoning
- English Grammar
- General Knowledge
- Verbal Ability

## Tech Stack
- **Backend:** Python Flask
- **Frontend:** HTML, CSS, JavaScript, Bootstrap 5
- **Database:** SQLite
- **Authentication:** Werkzeug password hashing

## Project Structure
```
aptest/
├── app.py              # Main Flask application
├── database.db         # SQLite database (auto-created)
├── templates/          # HTML templates
│   ├── base.html
│   ├── index.html
│   ├── admin_login.html
│   ├── admin_dashboard.html
│   ├── add_question.html
│   ├── edit_question.html
│   ├── upload_csv.html
│   ├── take_test.html
│   ├── result.html
│   └── review.html
├── static/
│   ├── css/
│   │   └── style.css
│   └── sample_questions.csv
├── uploads/            # CSV upload directory
└── README.md
```

## Local Setup

1. Make sure Python 3.8+ is installed

2. Install dependencies:
   ```bash
   pip install flask flask-sqlalchemy werkzeug
   ```

3. Run the application:
   ```bash
   python app.py
   ```

4. Open browser and navigate to:
   ```
   http://localhost:5000
   ```

## Default Admin Credentials
- **Username:** admin
- **Password:** admin123

## CSV Upload Format

To bulk upload questions, prepare a CSV file with these columns:
```
question_text,option_a,option_b,option_c,option_d,correct_answer,subject,difficulty
```

Example:
```csv
"What is 2+2?","3","4","5","6","B","Aptitude","Easy"
```

## Database Schema

### Users Table
- id (Primary Key)
- username (Unique)
- password_hash
- is_admin
- created_at

### Questions Table
- id (Primary Key)
- question_text
- option_a, option_b, option_c, option_d
- correct_answer
- subject
- difficulty
- created_at

### Test Results Table
- id (Primary Key)
- subject
- difficulty
- total_questions
- correct_answers
- wrong_answers
- score_percentage
- time_taken
- answers_data
- created_at

## Usage

### Taking a Test
1. Go to the home page
2. Select a subject from the dropdown
3. Choose difficulty level (Easy, Medium, Hard, or All)
4. Set number of questions and time limit
5. Click "Start Test"
6. Answer questions using radio buttons
7. Navigate with Previous/Next buttons
8. Submit when done or wait for auto-submit

### Managing Questions (Admin)
1. Login with admin credentials
2. View all questions in the dashboard
3. Add new questions with the "Add Question" button
4. Edit or delete existing questions
5. Bulk upload questions using CSV

## License
This project is for educational purposes.
