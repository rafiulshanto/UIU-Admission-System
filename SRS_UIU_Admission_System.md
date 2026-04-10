# Software Requirements Specification (SRS)
**Project:** UIU Admission Software Management
**Version:** 1.0
**Date:** April 10, 2026

## 1. Introduction
This document outlines the functional and non-functional requirements for the UIU Admission System. The goal is to provide a seamless digital application experience for students and an efficient management tool for the university.

## 2. Functional Requirements
* **FR1: User Registration:** Applicants must be able to create accounts using email/phone verification.
* **FR2: Online Application:** A multi-step form to collect personal, academic, and document data.
* **FR3: Document Management:** Secure upload for images and PDF transcripts.
* **FR4: Payment Gateway:** Integration with bKash, Nagad, and Rocket for application fee processing.
* **FR5: Admin Dashboard:** Verification of documents and automated merit list generation.
* **FR6: Notifications:** SMS and Email alerts for every stage of the application.

## 3. Non-Functional Requirements
* **Security:** Data must be encrypted using SSL. Role-based access control (RBAC) for admins.
* **Scalability:** System must handle 2,000+ concurrent users during peak hours.
* **Availability:** 99.9% uptime during the admission season.
* **Performance:** Page load time should be under 2 seconds.

## 4. Tech Stack
* **Frontend:** React.js / Vue.js
* **Backend:** Node.js / Laravel
* **Database:** PostgreSQL / MySQL
* **Hosting:** AWS / UIU Local Server
