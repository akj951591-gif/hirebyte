
# HireByte — AI Video Interview Agent

### AI-powered first-round interview platform with intelligent proctoring.

**The AI assists. A human decides.**

HireByte automates first-round interview screening using AI, real-time communication and intelligent proctoring. It generates role-specific interview questions, conducts AI-led voice interviews, monitors interview integrity and provides recruiters with evidence-backed evaluation reports.


## Overview

Traditional recruitment screening requires significant recruiter time and often leads to inconsistent evaluations. Remote interviews also make it difficult to monitor the interview environment.

HireByte addresses these challenges through an AI-powered interview agent that conducts structured interviews while keeping recruiters in control of the final hiring decision.

## Key Features

### 1. AI-Powered Interview Generation
- Generates role-specific questions using job descriptions and candidate resumes.
- Supports configurable difficulty, duration and question count.
- Creates evaluation rubrics for every question.
- Allows recruiters to review and approve questions.

### 2. AI Video Interview Agent
- Conducts automated first-round interviews.
- Uses browser-based Text-to-Speech and Speech-to-Text.
- Asks contextual follow-up questions.
- Provides an interactive candidate interview experience.

### 3. Intelligent Proctoring
- Face and head-pose detection using MediaPipe.
- Detects additional people in the interview environment.
- Logs tab switching and full-screen exit events.
- Supports a second camera through QR-based smartphone pairing.
- Records observations for human review rather than automatic rejection.

### 4. AI-Based Evaluation
- Generates question-wise scores from 0–10.
- Provides evidence-backed evaluation.
- Verifies supporting quotes against interview transcripts.
- Generates recruiter reports and PDF exports.
- Allows recruiters to review and override AI scores.

## How It Works

1. **Recruiter Setup:** Enter the job description, skills and interview settings.
2. **Resume Analysis:** Upload the candidate's resume in PDF or DOCX format.
3. **Question Generation:** AI generates questions and evaluation rubrics.
4. **Candidate Invitation:** Generate an invitation and access code.
5. **Candidate Onboarding:** Complete consent, camera and microphone checks.
6. **AI Interview:** The AI interviewer asks questions and listens to responses.
7. **Intelligent Proctoring:** Monitor interview observations through laptop and smartphone cameras.
8. **Evaluation:** Generate scores, verified evidence and a proctoring timeline.
9. **Recruiter Review:** Review the results and make the final decision.

## System Architecture

```text
           RECRUITER DASHBOARD
                   |
                   v
          ROLE & RESUME UPLOAD
                   |
                   v
           RESUME PARSING
             (FastAPI)
                   |
                   v
       AI QUESTION GENERATION
          + RUBRIC VALIDATION
                   |
                   v
          CANDIDATE ONBOARDING
                   |
          +--------+--------+
          |                 |
          v                 v
      AI INTERVIEW      PHONE CAMERA
       (TTS / STT)       (QR Pairing)
          |                 |
          +--------+--------+
                   |
                   v
          INTELLIGENT PROCTORING
                   |
                   v
          TRANSCRIPT & EVENTS
                   |
                   v
            AI EVALUATION
                   |
                   v
          RECRUITER DASHBOARD
                   |
                   v
        EVIDENCE-BASED REPORT
```

## Tech Stack

| Category | Technologies |
|---|---|
| Frontend | React 18, TypeScript, Vite |
| Styling | Tailwind CSS |
| Backend | Node.js 24, Express 5 |
| Database | PostgreSQL, Prisma 7 |
| AI Models | Google Gemini, Groq, xAI |
| Computer Vision | MediaPipe |
| Speech | Web Speech API |
| Real-time Communication | LiveKit |
| Resume Processing | Python, FastAPI |
| Document Parsing | PyMuPDF, python-docx |
| Validation | Zod |
| Deployment | Docker, AWS |
| Storage | Supabase / S3 |

## Engineering Highlights

- **Structured AI Responses:** JSON schema and Zod validation ensure consistent AI-generated outputs.
- **Evidence Verification:** Generated evaluation quotes are checked against actual interview transcripts.
- **Reliable Answer Saving:** Idempotency keys prevent duplicate answers during network retries.
- **Interview State Management:** Server-owned state prevents multiple tabs from starting the same interview.
- **Smarter Proctoring:** Sustained observations and personal baselines help reduce false alarms.
- **Human-in-the-Loop:** Recruiters retain control over evaluation and final decisions.

## Testing & Results

Reported project testing results:

| Metric | Result |
|---|---:|
| Frontend Tests | 54 Passing |
| Backend Unit Tests | 48 Passing |
| Default Interview Questions | 10 |
| Full-stack Deployment | Live |

Test coverage includes:
- Verification of evidence against interview transcripts.
- Prevention of duplicate answer submissions.
- Proctoring event detection.
- Full-screen exit handling.

## Getting Started

### Prerequisites

- Node.js 24
- Python 3
- PostgreSQL
- npm
- Docker (optional)
- API credentials for configured AI and media services.

### Clone the Repository

```bash
git clone https://github.com/akj951591-gif/hirebyte.git
cd hirebyte
```

### Environment Setup

Configure the environment variables required by the frontend, backend and resume parsing service.

Typical configuration includes:

- Database URL
- Gemini / LLM API credentials
- LiveKit credentials
- Storage credentials
- Frontend and backend API URLs

Never commit API keys or environment files containing secrets.

### Install Dependencies

Install Node.js dependencies in the respective frontend and backend directories:

```bash
npm install
```

Install Python dependencies in the resume parsing service:

```bash
pip install -r requirements.txt
```

### Run the Application

Start the frontend, backend and Python services using their respective development scripts.

Refer to the individual service configurations and package scripts for exact commands.

## Future Improvements

- Audio-based proctoring.
- Multilingual interview support.
- Real-time recruiter dashboard updates.
- Background job queue for scalable evaluation.
- Email-based interview invitations.
- Applicant Tracking System (ATS) integration.

## Responsible AI

HireByte is designed to assist recruiters, not replace human judgement. Proctoring observations are not automatic proof of misconduct, and all important evaluation decisions remain under human control.

