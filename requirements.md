# Arovia - AI Health Desk Agent
## Requirements Document

### 1. Project Overview

**Project Name:** Arovia - AI Health Desk Agent

**Purpose:** An AI-powered triage system that serves as the first point of contact in healthcare facilities, providing instant symptom assessment, emergency detection, urgency scoring, and facility matching for India's public health system.

**Target Users:**
- Primary: Patients seeking medical care at public health facilities
- Secondary: Healthcare workers (nurses, front-desk staff) using the system for triage
- Tertiary: Healthcare administrators monitoring system performance

---

### 2. Functional Requirements

#### 2.1 Patient Input Processing

**FR-2.1.1: Text Input Interface**
- The system SHALL accept patient symptom descriptions via text input
- The system SHALL support input in English and Hindi languages
- The system SHALL handle input strings up to 2000 characters
- The system SHALL sanitize and validate input for security

**FR-2.1.2: Voice Input Interface**
- The system SHALL accept audio input for symptom description
- The system SHALL support audio formats: WAV, MP3, M4A
- The system SHALL transcribe audio to text using Whisper-Large model
- The system SHALL support Hindi, English, Telugu, and Tamil languages
- The system SHALL handle background noise and accent variations
- The system SHALL provide transcription accuracy of >85% WER

#### 2.2 Symptom Analysis & Triage

**FR-2.2.1: Symptom Extraction**
- The system SHALL extract chief complaint from patient input
- The system SHALL identify all mentioned symptoms with severity indicators
- The system SHALL capture symptom duration and progression
- The system SHALL identify associated symptoms and context

**FR-2.2.2: Urgency Scoring**
- The system SHALL assign an urgency score from 1-10 scale
  - 1-3: Routine/Non-urgent (Green)
  - 4-6: Urgent (Yellow)
  - 7-10: Emergency (Red)
- The system SHALL use validated medical triage protocols
- The system SHALL provide reasoning for the urgency score
- The system SHALL be consistent within ±1 point for similar cases

**FR-2.2.3: Red Flag Detection**
- The system SHALL identify life-threatening symptoms (red flags)
- The system SHALL detect cardiac emergencies (chest pain, MI symptoms)
- The system SHALL detect neurological emergencies (stroke, seizure)
- The system SHALL detect respiratory emergencies (severe dyspnea, choking)
- The system SHALL detect trauma emergencies (severe bleeding, head injury)
- The system SHALL detect mental health crises (suicide ideation, self-harm)
- The system SHALL achieve 100% detection rate for emergency keywords

**FR-2.2.4: Risk Assessment**
- The system SHALL identify potential medical conditions
- The system SHALL list potential risks and complications
- The system SHALL recommend appropriate medical specialty
- The system SHALL provide differential diagnosis considerations

#### 2.3 Emergency Detection & Escalation

**FR-2.3.1: Emergency Keyword Detection**
- The system SHALL maintain a comprehensive emergency keyword database
- The system SHALL perform real-time keyword matching (case-insensitive)
- The system SHALL trigger immediate escalation for any emergency keyword
- The system SHALL override urgency score to 10 when emergency detected

**FR-2.3.2: Emergency Response Protocol**
- The system SHALL display prominent emergency alert (visual + text)
- The system SHALL recommend immediate 108 emergency call
- The system SHALL advise against self-transport for critical cases
- The system SHALL prioritize nearest emergency-capable facilities

#### 2.4 Facility Matching & Geolocation

**FR-2.4.1: Location Services**
- The system SHALL accept user location via text address or coordinates
- The system SHALL geocode text addresses to latitude/longitude
- The system SHALL use OpenStreetMap API for facility search
- The system SHALL search within configurable radius (default: 10km)
- The system SHALL handle location errors gracefully

**FR-2.4.2: Facility Search & Filtering**
- The system SHALL search for clinics and hospitals in the area
- The system SHALL filter facilities by required specialty
- The system SHALL retrieve facility metadata (name, services, contact)
- The system SHALL calculate distance from user location
- The system SHALL sort facilities by distance (nearest first)
- The system SHALL return top 3 most appropriate facilities

**FR-2.4.3: Facility Information Display**
- The system SHALL display facility name and type
- The system SHALL display distance in kilometers
- The system SHALL display available specialties/services
- The system SHALL provide map links for navigation
- The system SHALL display estimated travel time

#### 2.5 Referral Note Generation

**FR-2.5.1: Structured Documentation**
- The system SHALL generate medical-compliant referral notes
- The system SHALL include clinical summary section
- The system SHALL include urgency assessment section
- The system SHALL include potential risks section
- The system SHALL include recommended facilities section
- The system SHALL include timestamp and system version

**FR-2.5.2: Referral Note Content**
- The system SHALL document chief complaint clearly
- The system SHALL list all identified symptoms
- The system SHALL display urgency score with visual indicator
- The system SHALL list all red flags (if any)
- The system SHALL list potential conditions and risks
- The system SHALL include medical disclaimer

**FR-2.5.3: Referral Note Output**
- The system SHALL display referral note in readable format
- The system SHALL support downloadable format (PDF/TXT)
- The system SHALL support printable format
- The system SHALL maintain consistent formatting

---

### 3. Non-Functional Requirements

#### 3.1 Performance Requirements

**NFR-3.1.1: Response Time**
- The system SHALL complete triage assessment within 5 seconds
- The system SHALL transcribe audio within 3 seconds
- The system SHALL perform facility search within 2 seconds
- The system SHALL generate referral note within 1 second

**NFR-3.1.2: Throughput**
- The system SHALL support 100 concurrent users
- The system SHALL handle 1000 assessments per hour
- The system SHALL maintain performance under peak load

**NFR-3.1.3: Availability**
- The system SHALL maintain 99% uptime during operational hours
- The system SHALL recover from failures within 5 minutes
- The system SHALL provide graceful degradation for non-critical features

#### 3.2 Security & Privacy Requirements

**NFR-3.2.1: Data Privacy**
- The system SHALL NOT store personal health information
- The system SHALL NOT require user authentication
- The system SHALL process data in-session only
- The system SHALL delete all data after session completion
- The system SHALL comply with India's Digital Personal Data Protection Act 2023

**NFR-3.2.2: Input Security**
- The system SHALL sanitize all user inputs
- The system SHALL prevent SQL injection attacks
- The system SHALL prevent XSS attacks
- The system SHALL validate all API inputs

**NFR-3.2.3: API Security**
- The system SHALL secure API keys using environment variables
- The system SHALL use HTTPS for all external API calls
- The system SHALL implement rate limiting
- The system SHALL log security events

#### 3.3 Reliability & Safety Requirements

**NFR-3.3.1: Medical Safety**
- The system SHALL include medical disclaimer on all outputs
- The system SHALL never claim to provide medical diagnosis
- The system SHALL recommend professional consultation
- The system SHALL prioritize patient safety over convenience

**NFR-3.3.2: Error Handling**
- The system SHALL handle API failures gracefully
- The system SHALL provide meaningful error messages
- The system SHALL log all errors for debugging
- The system SHALL never expose sensitive error details to users

**NFR-3.3.3: Accuracy Requirements**
- The system SHALL achieve 100% emergency detection accuracy
- The system SHALL achieve 90% urgency scoring accuracy (±1 point)
- The system SHALL achieve 85% speech recognition accuracy
- The system SHALL validate against clinical test cases

#### 3.4 Usability Requirements

**NFR-3.4.1: User Interface**
- The system SHALL provide intuitive, simple interface
- The system SHALL support mobile and desktop browsers
- The system SHALL use clear, non-technical language
- The system SHALL provide visual urgency indicators (colors)

**NFR-3.4.2: Accessibility**
- The system SHALL support voice input for low-literacy users
- The system SHALL use large, readable fonts
- The system SHALL provide high-contrast visual elements
- The system SHALL support screen readers

**NFR-3.4.3: Multilingual Support**
- The system SHALL support Hindi and English interfaces
- The system SHALL support Hindi, English, Telugu, Tamil voice input
- The system SHALL maintain accuracy across languages

#### 3.5 Maintainability Requirements

**NFR-3.5.1: Code Quality**
- The system SHALL follow PEP 8 style guidelines for Python
- The system SHALL maintain modular architecture
- The system SHALL include comprehensive documentation
- The system SHALL achieve 80% code coverage with tests

**NFR-3.5.2: Monitoring & Logging**
- The system SHALL log all triage assessments (anonymized)
- The system SHALL log all errors and exceptions
- The system SHALL track performance metrics
- The system SHALL provide health check endpoints

---

### 4. System Constraints

#### 4.1 Technical Constraints

**TC-4.1.1: Technology Stack**
- Backend: Python 3.11+
- LLM: Llama 3.3 70B via Groq Cloud API
- Framework: LangChain for orchestration
- Speech: Whisper-Large model
- Geolocation: OpenStreetMap API
- Frontend: React + Vite + Tailwind CSS
- API: FastAPI

**TC-4.1.2: External Dependencies**
- Groq API for LLM inference
- OpenStreetMap API for geolocation
- Internet connectivity required

**TC-4.1.3: Resource Constraints**
- Maximum audio file size: 25MB
- Maximum text input: 2000 characters
- API rate limits as per provider terms

#### 4.2 Regulatory Constraints

**RC-4.2.1: Medical Device Classification**
- System is a clinical decision support tool (not diagnostic device)
- Likely Class A/B under India's Medical Device Rules 2017
- Must include appropriate disclaimers

**RC-4.2.2: Data Protection**
- Must comply with Digital Personal Data Protection Act 2023
- Must not store personal health information
- Must provide transparency in data processing

---

### 5. Acceptance Criteria

#### 5.1 Emergency Detection Validation

**AC-5.1.1:** Given a patient input containing emergency keywords (e.g., "chest pain", "can't breathe"), the system SHALL detect the emergency, assign urgency score of 10, and display emergency alert.

**AC-5.1.2:** Given 10 test cases with cardiac, neurological, respiratory, and trauma emergencies, the system SHALL achieve 100% detection rate.

#### 5.2 Urgency Scoring Validation

**AC-5.2.1:** Given patient inputs with varying severity levels, the system SHALL assign appropriate urgency scores (1-10) consistent with medical triage protocols.

**AC-5.2.2:** Given the same symptom description, the system SHALL produce urgency scores within ±1 point across multiple runs.

#### 5.3 Facility Matching Validation

**AC-5.3.1:** Given a valid user location, the system SHALL return top 3 nearest healthcare facilities within 2 seconds.

**AC-5.3.2:** Given an urgency score of 10, the system SHALL prioritize emergency-capable facilities.

#### 5.4 Voice Input Validation

**AC-5.4.1:** Given audio input in Hindi or English, the system SHALL transcribe with >85% accuracy (WER).

**AC-5.4.2:** Given audio with background noise, the system SHALL still produce usable transcription.

#### 5.5 End-to-End Performance

**AC-5.5.1:** Given patient input (text or voice), the system SHALL complete full triage assessment and generate referral note within 5 seconds.

**AC-5.5.2:** Given 100 concurrent users, the system SHALL maintain response times within acceptable limits.

#### 5.6 Safety & Compliance

**AC-5.6.1:** Every system output SHALL include medical disclaimer.

**AC-5.6.2:** The system SHALL NOT store any personal health information after session ends.

---

### 6. User Stories

#### Epic 1: Patient Symptom Assessment

**US-1.1:** As a patient, I want to describe my symptoms in text so that I can get quick triage assessment.

**US-1.2:** As a patient, I want to speak my symptoms in my native language so that I don't need to type.

**US-1.3:** As a patient, I want to see how urgent my condition is so that I know if I need immediate care.

#### Epic 2: Emergency Detection

**US-2.1:** As a patient with emergency symptoms, I want the system to immediately alert me so that I can seek urgent care.

**US-2.2:** As a patient, I want clear instructions on what to do in an emergency so that I can act quickly.

#### Epic 3: Facility Matching

**US-3.1:** As a patient, I want to find nearby clinics that can treat my condition so that I can get appropriate care.

**US-3.2:** As a patient, I want to see distances and directions to facilities so that I can choose the most accessible option.

#### Epic 4: Referral Documentation

**US-4.1:** As a patient, I want a printed referral note so that I can show it to the doctor.

**US-4.2:** As a healthcare worker, I want structured triage information so that I can quickly understand the patient's condition.

---

### 7. Out of Scope

The following items are explicitly OUT OF SCOPE for the initial release:

- **Medical diagnosis:** System provides triage only, not diagnosis
- **Treatment recommendations:** System does not prescribe treatments
- **Appointment booking:** System does not schedule appointments
- **Electronic health records:** System does not maintain patient records
- **Telemedicine:** System does not provide remote consultations
- **Payment processing:** System does not handle billing
- **User accounts:** System does not require registration/login
- **Historical tracking:** System does not track patient history
- **Prescription generation:** System does not create prescriptions
- **Lab test ordering:** System does not order diagnostic tests

---

### 8. Assumptions & Dependencies

#### 8.1 Assumptions

- Users have internet connectivity
- Users can provide location information
- OpenStreetMap has adequate facility data for target regions
- Groq API maintains acceptable uptime and performance
- Users understand this is a triage tool, not a diagnostic system

#### 8.2 Dependencies

- Groq Cloud API availability and performance
- OpenStreetMap API availability
- Whisper model availability
- Python 3.11+ runtime environment
- Modern web browser support

---

### 9. Success Metrics

#### 9.1 Technical Metrics

- Emergency detection accuracy: 100%
- Urgency scoring accuracy: 90% (±1 point)
- Speech recognition accuracy: >85% WER
- End-to-end latency: <5 seconds
- System uptime: >99%

#### 9.2 User Metrics

- User satisfaction score: >4/5
- Task completion rate: >95%
- Error rate: <5%

#### 9.3 Clinical Metrics

- Appropriate triage rate: >90%
- False emergency rate: <5%
- Facility match relevance: >85%

---

**Document Version:** 1.0  
**Last Updated:** 2026-02-15  
**Status:** Draft for Review
