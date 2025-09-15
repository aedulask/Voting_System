# FaceVote: Facial Recognition Based Online Voting System

## Project Overview
**FaceVote** is a secure online voting platform that leverages real-time facial recognition via webcam to authenticate voters before they cast their vote. The system ensures **one-person-one-vote security**, provides live camera previews, and stores data efficiently using SQLite.

**Category:** Web Application / AI-assisted Voting Systems

---

## Problem Statement
Traditional voting systems often face challenges such as duplicate voting, impersonation, and manual verification errors.FaceVote automates voter authentication using **facial recognition**, making elections faster, secure, and tamper-proof.

---

##  Author
- A.shrikanta

---

## Features
- **User Registration:** Enter name, voter ID, Aadhaar, and scan face via webcam.  
- **Secure Authentication:** Real-time facial recognition login.  
- **Single Vote Restriction:** Prevents double voting.  
- **Live Camera Preview:** Embedded in registration and login pages.  
- **Vote Results:** View candidate standings in real-time.  
- **SQLite Database:** Lightweight and fast.  
- **Styled UI:** Bootstrap-based responsive design.  

---

## Technology Stack
- **Frontend:** HTML5, CSS3, Bootstrap 5  
- **Backend:** Flask (Python)  
- **Database:** SQLite  
- **AI Module:** `face_recognition`, OpenCV  

---

## System Architecture & Workflow

+--------------------+
| Frontend (HTML, |
| CSS, Bootstrap) |
+---------+----------+
|
v
+--------------------+
| Backend (Flask) |
| Facial Recognition|
+---------+----------+
|
v
+--------------------+
| SQLite Database |
| User & Vote Storage|
+--------------------+

## Workflow

1. **Homepage:** User selects Register or Login  
2. **Register:** Enter voter details and capture face via webcam  
3. **Login:** Voter ID + facial recognition authentication  
4. **Vote:** Choose candidate and submit vote  
5. **Success Page:** Vote confirmation displayed  
6. **Results Page:** Real-time vote count shown  

---

## Security Features

1. Face encodings stored securely as binary blobs
2. Duplicate face detection to prevent impersonation
3. One-time voting logic using flags in DB
4. No admin backdoor — user-only flow

---

## Future Enhancements

1. OTP verification via email/SMS
2. Admin dashboard for analytics
3. Refreshable live vote counts
4. Export results as PDF/CSV
5. Cloud deployment (Heroku, Render)


