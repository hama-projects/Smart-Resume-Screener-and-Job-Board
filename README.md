# Smart Resume Screener & Job Board

A web-based recruitment platform that automates job matching between applicants and employers using Natural Language Processing (NLP) techniques.

The system reduces manual resume screening effort by ranking candidates based on similarity between resumes and job descriptions.

---

## Overview

The Smart Resume Screener & Job Board is designed to streamline the hiring process by combining:

- Job posting system for employers
- Resume submission system for applicants
- Automated resume screening using NLP
- Ranked candidate evaluation system

The system uses TF-IDF vectorization and Cosine Similarity to compute match scores between resumes and job descriptions.

---

## User Roles

### Applicant
- Register and login
- Browse and search job listings
- Apply for jobs
- Upload PDF resumes
- View application history and status

### Employer
- Create and manage job postings
- View applicants for each job
- View ranked candidates based on match score
- Download resumes

### Admin
- Manage users and job postings
- Monitor platform activity
- Remove spam or invalid content
- View system statistics

---

## Core Features

### Job Management
- Create, update, and delete job postings
- Add job requirements, skills, and descriptions

### Resume Screening (NLP Module)
- Extract text from PDF resumes
- Preprocess text (lowercase, remove stopwords, punctuation)
- Apply TF-IDF vectorization
- Compute cosine similarity scores
- Rank applicants automatically

### Application System
- Job application submission
- Duplicate application prevention
- Application tracking system

### Admin Dashboard
- User management
- Job moderation
- System statistics monitoring

---

## Tech Stack

- Frontend: HTML, CSS, Bootstrap
- Backend: Python (Flask)
- Database: SQLite
- NLP Libraries:
  - Scikit-learn
  - NLTK
  - PyPDF2

---

## System Architecture

```
Applicant / Employer / Admin
            ↓
        Flask Backend
            ↓
     NLP Resume Engine
            ↓
     SQLite Database
```

---

## Functional Workflow

1. Employer posts job
2. Applicant uploads resume (PDF)
3. System extracts resume text
4. NLP engine compares resume with job description
5. Similarity score is generated
6. Candidates are ranked automatically

---

## Performance Requirements

- Resume processing ≤ 5 seconds
- Multi-user support
- Fast job search and application handling

---

## Security Features

- Password hashing
- Session-based authentication
- PDF-only upload validation
- SQL injection protection

---

## Future Improvements

- Machine learning-based ranking improvements
- Advanced resume parsing (named entity recognition)
- AI-based job recommendation system
- Email notification system
- Deployment on cloud (AWS / Azure)

---

## Note

This project is an academic FYP developed for learning purposes and does not represent a production recruitment system.

---

## Author

Moiz Ahmed  
BS Computer Science – Virtual University of Pakistan
