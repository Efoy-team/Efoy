# Efoy (እፎይ)

**A Digital Mental Wellness and Therapy Platform**

## About the Project

Efoy is a digital mental wellness platform designed to make psychological support more accessible, private, and convenient. It connects individuals seeking mental health support with qualified therapists while providing tools for communication, guided exercises, and continuous wellness monitoring.

The platform also introduces **Zemede**, an AI-powered wellness companion that supports patients through structured, consent-based voice conversations and journaling.

## Problem Statement

Access to mental health support can be limited by stigma, accessibility challenges, availability of qualified professionals, and the difficulty of maintaining consistent communication between therapy sessions.

Efoy aims to address these challenges through a secure digital platform that supports patients and therapists throughout the care process.

## Key Features

- **Therapist Discovery:** Find therapists based on specialization and relevant preferences.
- **Private Therapy Workspace:** Secure patient-therapist collaboration.
- **Real-Time Communication:** Chat, audio, and video sessions.
- **Exercises and Journaling:** Therapist-assigned activities and configurable journal questions.
- **Zemede AI Companion:** Consent-based voice conversations, guided follow-ups, and structured journal generation.
- **Appointment Management:** Scheduling and reminders.
- **Administration:** Therapist verification and platform management.

## Technology Stack

| Component | Technologies |
|---|---|
| Patient application | Flutter, Riverpod |
| Therapist dashboard | React, TypeScript, Tailwind CSS |
| Backend | NestJS, TypeScript |
| Database | PostgreSQL, Prisma |
| Agentic AI | Python, FastAPI, LangGraph, Gemini |
| Voice interaction | STT/TTS integration |
| Real-time communication | LiveKit, Socket.IO |
| Background jobs | Redis, BullMQ |
| Deployment | Docker, Docker Compose, Nginx |

## Development Roadmap

The project is organized into four seven-day sprints:

1. **Sprint 1 — Foundation and Client Acquisition**
2. **Sprint 2 — Core Platform Development**
3. **Sprint 3 — AI and System Integration**
4. **Sprint 4 — Testing and Deployment**

## Team

The project is developed by a seven-member team with responsibilities across project management, backend development, mobile development, frontend development, AI engineering, real-time communication, and UI/UX.

See [Team Responsibilities](docs/07-team-responsibilities.md).

## Documentation

Detailed project documentation is available in the `docs/` directory.

- [Project Overview](docs/01-project-overview.md)
- [Functional Requirements](docs/03-functional-requirements.md)
- [System Architecture](docs/04-system-architecture.md)
- [Implementation Roadmap](docs/06-implementation-roadmap.md)
- [Team Responsibilities](docs/07-team-responsibilities.md)
- [Sprint Plans](docs/08-sprint-plans/)

## Important Privacy Principle

Efoy is designed with patient privacy, consent, and secure handling of sensitive information as core requirements. AI conversations and journal information must only be accessed and processed according to the patient's permissions and the platform's authorization rules.

## Project Status

Under development.