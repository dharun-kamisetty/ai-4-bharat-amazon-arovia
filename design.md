# Arovia - AI Health Desk Agent
## Design Document

### 1. System Architecture Overview

**Architecture Style:** Microservices with Event-Driven Components

**Core Principles:**
- Separation of concerns (triage, geolocation, voice processing)
- Stateless design (no session persistence)
- Fail-safe mechanisms (graceful degradation)
- Privacy-by-design (no data storage)

---

### 2. High-Level Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                     PRESENTATION LAYER                       │
│                                                              │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐     │
│  │   Web UI     │  │  Voice UI    │  │   API UI     │     │
│  │  (React)     │  │  (Recorder)  │  │  (Swagger)   │     │
│  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘     │
└─────────┼──────────────────┼──────────────────┼────────────┘
          │                  │                  │
          └──────────────────┴──────────────────┘
                             │
┌────────────────────────────┼────────────────────────────────┐
│                     APPLICATION LAYER                        │
│                      (FastAPI Backend)                       │
│                            │                                 │
│  ┌─────────────────────────┴─────────────────────────┐     │
│  │           API Gateway / Router                     │     │
│  │  /triage  /voice  /facilities  /health            │     │
│  └─────┬──────────┬──────────┬──────────┬────────────┘     │
│        │          │          │          │                   │
│  ┌─────▼──────┐ ┌▼─────────┐ ┌▼────────▼──┐ ┌───────────┐ │
│  │  Triage    │ │  Voice   │ │  Facility  │ │ Referral  │ │
│  │  Service   │ │  Service │ │  Service   │ │ Generator │ │
│  └─────┬──────┘ └┬─────────┘ └┬───────────┘ └───────────┘ │
└────────┼─────────┼─────────────┼──────────────────────────┘
         │         │             │
┌────────┼─────────┼─────────────┼──────────────────────────┐
│        │         │             │    INTEGRATION LAYER      │
│  ┌─────▼──────┐ ┌▼─────────┐ ┌▼───────────┐              │
│  │   Groq     │ │ Whisper  │ │    OSM     │              │
│  │   Client   │ │  Client  │ │   Client   │              │
│  └────────────┘ └──────────┘ └────────────┘              │
└─────────────────────────────────────────────────────────────┘
```

---

### 3. Component Design

#### 3.1 Triage Service

**Responsibility:** Analyze patient symptoms and generate triage assessment

**Inputs:**
- Patient symptom description (text)
- Optional: Patient demographics (age, gender)

**Outputs:**
- TriageAssessment object (Pydantic model)

**Key Components:**

**3.1.1 Emergency Detector**
```python
class EmergencyDetector:
    """Rule-based emergency keyword detection"""
    
    EMERGENCY_KEYWORDS = {
        "cardiac": ["chest pain", "heart attack", "crushing pressure", 
                    "pain radiating to arm", "severe palpitations"],
        "neurological": ["stroke", "face drooping", "slurred speech",
                        "sudden severe headache", "seizure", "unconscious"],
        "respiratory": ["can't breathe", "choking", "blue lips",
                       "severe shortness of breath", "gasping"],
        "trauma": ["severe bleeding", "head injury", "broken bone",
                  "penetrating wound", "unconscious after injury"],
        "mental_health": ["suicide", "want to die", "self-harm", "kill myself"]
    }
    
    def detect(self, text: str) -> Tuple[bool, Optional[str]]:
        """Returns (is_emergency, category)"""
        text_lower = text.lower()
        for category, keywords in self.EMERGENCY_KEYWORDS.items():
            if any(keyword in text_lower for keyword in keywords):
                return True, category
        return False, None
```

**3.1.2 Triage Agent (LangChain)**
```python
class TriageAgent:
    """LLM-powered triage assessment using LangChain"""
    
    def __init__(self):
        self.llm = ChatGroq(
            model="llama-3.3-70b-versatile",
            temperature=0.1,  # Low temperature for consistency
            max_tokens=1000
        )
        self.parser = PydanticOutputParser(pydantic_object=TriageAssessment)
        self.prompt = self._build_prompt()
    
    def _build_prompt(self) -> ChatPromptTemplate:
        """Medical triage prompt with structured output"""
        return ChatPromptTemplate.from_messages([
            ("system", TRIAGE_SYSTEM_PROMPT),
            ("human", "{symptoms}")
        ])
    
    def assess(self, symptoms: str) -> TriageAssessment:
        """Perform triage assessment"""
        chain = self.prompt | self.llm | self.parser
        assessment = chain.invoke({"symptoms": symptoms})
        
        # Override urgency if emergency detected
        is_emergency, category = EmergencyDetector().detect(symptoms)
        if is_emergency:
            assessment.urgency_score = 10
            assessment.red_flags.append(f"EMERGENCY: {category}")
        
        return assessment
```

**3.1.3 Data Models**
```python
from pydantic import BaseModel, Field, validator
from typing import List, Optional

class TriageAssessment(BaseModel):
    """Structured triage assessment output"""
    
    chief_complaint: str = Field(
        description="Primary symptom or reason for visit"
    )
    symptoms: List[str] = Field(
        description="List of all identified symptoms"
    )
    urgency_score: int = Field(
        ge=1, le=10,
        description="Urgency score: 1=routine, 10=life-threatening"
    )
    red_flags: List[str] = Field(
        default=[],
        description="Life-threatening symptoms requiring immediate attention"
    )
    potential_risks: List[str] = Field(
        description="Possible conditions or complications"
    )
    recommended_specialty: str = Field(
        description="Medical specialty for referral"
    )
    reasoning: Optional[str] = Field(
        default=None,
        description="Explanation for urgency score"
    )
    
    @validator('urgency_score')
    def validate_urgency(cls, v):
        if not 1 <= v <= 10:
            raise ValueError('Urgency score must be between 1 and 10')
        return v
    
    @property
    def urgency_category(self) -> str:
        """Convert score to category"""
        if self.urgency_score >= 7:
            return "EMERGENCY"
        elif self.urgency_score >= 4:
            return "URGENT"
        else:
            return "ROUTINE"
    
    @property
    def urgency_color(self) -> str:
        """Visual indicator color"""
        if self.urgency_score >= 7:
            return "🔴"
        elif self.urgency_score >= 4:
            return "🟡"
        else:
            return "🟢"
```

---

#### 3.2 Voice Processing Service

**Responsibility:** Convert audio input to text transcription

**Inputs:**
- Audio file (WAV, MP3, M4A)
- Language hint (optional)

**Outputs:**
- Transcribed text string

**Implementation:**
```python
import whisper
from typing import Optional

class VoiceProcessor:
    """Whisper-based speech-to-text service"""
    
    def __init__(self, model_size: str = "large"):
        self.model = whisper.load_model(model_size)
        self.supported_languages = ["hi", "en", "te", "ta"]
    
    def transcribe(
        self, 
        audio_path: str, 
        language: Optional[str] = None
    ) -> dict:
        """
        Transcribe audio to text
        
        Returns:
            {
                "text": str,
                "language": str,
                "confidence": float
            }
        """
        try:
            result = self.model.transcribe(
                audio_path,
                language=language,  # Auto-detect if None
                fp16=False  # CPU compatibility
            )
            
            return {
                "text": result["text"],
                "language": result.get("language", "unknown"),
                "confidence": self._calculate_confidence(result)
            }
        except Exception as e:
            raise VoiceProcessingError(f"Transcription failed: {str(e)}")
    
    def _calculate_confidence(self, result: dict) -> float:
        """Calculate average confidence from segments"""
        if "segments" not in result:
            return 0.0
        
        segments = result["segments"]
        if not segments:
            return 0.0
        
        avg_confidence = sum(
            seg.get("no_speech_prob", 1.0) 
            for seg in segments
        ) / len(segments)
        
        return 1.0 - avg_confidence  # Invert no_speech_prob
```

**Audio Validation:**
```python
class AudioValidator:
    """Validate audio files before processing"""
    
    MAX_FILE_SIZE = 25 * 1024 * 1024  # 25MB
    ALLOWED_FORMATS = [".wav", ".mp3", ".m4a", ".ogg"]
    
    @staticmethod
    def validate(file_path: str) -> bool:
        """Validate audio file"""
        # Check file size
        if os.path.getsize(file_path) > AudioValidator.MAX_FILE_SIZE:
            raise ValueError("Audio file too large (max 25MB)")
        
        # Check format
        ext = os.path.splitext(file_path)[1].lower()
        if ext not in AudioValidator.ALLOWED_FORMATS:
            raise ValueError(f"Unsupported format. Allowed: {AudioValidator.ALLOWED_FORMATS}")
        
        return True
```

---

#### 3.3 Facility Matching Service

**Responsibility:** Find nearby healthcare facilities based on location and requirements

**Inputs:**
- User location (address or coordinates)
- Search radius (default: 10km)
- Required specialty (optional)
- Urgency level (for prioritization)

**Outputs:**
- List of Facility objects (top 3)

**Implementation:**
```python
from geopy.geocoders import Nominatim
from geopy.distance import geodesic
import requests
from typing import List, Optional, Tuple

class FacilityMatcher:
    """OpenStreetMap-based facility search"""
    
    def __init__(self):
        self.geolocator = Nominatim(user_agent="arovia-health-agent")
        self.osm_api = "https://overpass-api.de/api/interpreter"
    
    def find_facilities(
        self,
        location: str,
        radius_km: int = 10,
        specialty: Optional[str] = None,
        urgency_score: int = 1
    ) -> List[Facility]:
        """Find nearby healthcare facilities"""
        
        # Step 1: Geocode location
        coords = self._geocode_location(location)
        if not coords:
            raise LocationError(f"Could not geocode location: {location}")
        
        # Step 2: Query OSM for facilities
        facilities = self._query_osm(coords, radius_km, urgency_score)
        
        # Step 3: Filter by specialty if provided
        if specialty:
            facilities = self._filter_by_specialty(facilities, specialty)
        
        # Step 4: Calculate distances and sort
        facilities = self._calculate_distances(facilities, coords)
        
        # Step 5: Return top 3
        return facilities[:3]
    
    def _geocode_location(self, location: str) -> Optional[Tuple[float, float]]:
        """Convert address to coordinates"""
        try:
            result = self.geolocator.geocode(location)
            if result:
                return (result.latitude, result.longitude)
        except Exception as e:
            print(f"Geocoding error: {e}")
        return None
    
    def _query_osm(
        self, 
        coords: Tuple[float, float], 
        radius_km: int,
        urgency_score: int
    ) -> List[dict]:
        """Query OpenStreetMap Overpass API"""
        
        lat, lon = coords
        radius_m = radius_km * 1000
        
        # Prioritize hospitals for emergencies
        if urgency_score >= 7:
            amenity_filter = '["amenity"="hospital"]["emergency"="yes"]'
        else:
            amenity_filter = '["amenity"~"hospital|clinic|doctors"]'
        
        query = f"""
        [out:json][timeout:25];
        (
          node{amenity_filter}(around:{radius_m},{lat},{lon});
          way{amenity_filter}(around:{radius_m},{lat},{lon});
        );
        out body;
        >;
        out skel qt;
        """
        
        try:
            response = requests.post(
                self.osm_api,
                data={"data": query},
                timeout=10
            )
            response.raise_for_status()
            return response.json().get("elements", [])
        except Exception as e:
            print(f"OSM query error: {e}")
            return []
    
    def _filter_by_specialty(
        self, 
        facilities: List[dict], 
        specialty: str
    ) -> List[dict]:
        """Filter facilities by specialty"""
        specialty_lower = specialty.lower()
        filtered = []
        
        for facility in facilities:
            tags = facility.get("tags", {})
            specialties = tags.get("healthcare:speciality", "").lower()
            
            if specialty_lower in specialties or specialty_lower in tags.get("name", "").lower():
                filtered.append(facility)
        
        return filtered if filtered else facilities  # Return all if no matches
    
    def _calculate_distances(
        self, 
        facilities: List[dict], 
        user_coords: Tuple[float, float]
    ) -> List[Facility]:
        """Calculate distances and convert to Facility objects"""
        
        facility_objects = []
        
        for fac in facilities:
            lat = fac.get("lat") or fac.get("center", {}).get("lat")
            lon = fac.get("lon") or fac.get("center", {}).get("lon")
            
            if not lat or not lon:
                continue
            
            distance = geodesic(user_coords, (lat, lon)).kilometers
            
            tags = fac.get("tags", {})
            facility_objects.append(Facility(
                name=tags.get("name", "Unnamed Facility"),
                type=tags.get("amenity", "clinic"),
                latitude=lat,
                longitude=lon,
                distance_km=round(distance, 2),
                specialties=tags.get("healthcare:speciality", "General").split(";"),
                phone=tags.get("phone", "N/A"),
                address=tags.get("addr:full", "N/A")
            ))
        
        # Sort by distance
        facility_objects.sort(key=lambda x: x.distance_km)
        return facility_objects


class Facility(BaseModel):
    """Healthcare facility data model"""
    
    name: str
    type: str  # hospital, clinic, doctors
    latitude: float
    longitude: float
    distance_km: float
    specialties: List[str]
    phone: str
    address: str
    
    @property
    def map_link(self) -> str:
        """Generate Google Maps link"""
        return f"https://www.google.com/maps?q={self.latitude},{self.longitude}"
    
    @property
    def estimated_travel_time(self) -> str:
        """Estimate travel time (rough calculation)"""
        # Assume 30 km/h average speed in urban areas
        time_minutes = int((self.distance_km / 30) * 60)
        return f"{time_minutes} min"
```

---

#### 3.4 Referral Note Generator

**Responsibility:** Generate medical-compliant referral documentation

**Inputs:**
- TriageAssessment object
- List of Facility objects
- Timestamp

**Outputs:**
- Formatted referral note (string)

**Implementation:**
```python
from datetime import datetime
from typing import List

class ReferralGenerator:
    """Generate medical referral notes"""
    
    @staticmethod
    def generate(
        assessment: TriageAssessment,
        facilities: List[Facility],
        timestamp: Optional[datetime] = None
    ) -> str:
        """Generate formatted referral note"""
        
        if timestamp is None:
            timestamp = datetime.now()
        
        # Build referral note sections
        header = ReferralGenerator._build_header()
        clinical_summary = ReferralGenerator._build_clinical_summary(assessment)
        urgency_section = ReferralGenerator._build_urgency_section(assessment)
        risks_section = ReferralGenerator._build_risks_section(assessment)
        facilities_section = ReferralGenerator._build_facilities_section(facilities)
        footer = ReferralGenerator._build_footer(timestamp)
        
        # Combine all sections
        referral_note = "\n".join([
            header,
            clinical_summary,
            urgency_section,
            risks_section,
            facilities_section,
            footer
        ])
        
        return referral_note
    
    @staticmethod
    def _build_header() -> str:
        return """
╔════════════════════════════════════════════════════════╗
║              PATIENT REFERRAL DOCUMENTATION            ║
╚════════════════════════════════════════════════════════╝
"""
    
    @staticmethod
    def _build_clinical_summary(assessment: TriageAssessment) -> str:
        symptoms_list = ", ".join(assessment.symptoms)
        return f"""
🩺 CLINICAL SUMMARY:
   Chief Complaint: {assessment.chief_complaint}
   Symptoms: {symptoms_list}
   Recommended Specialty: {assessment.recommended_specialty}
"""
    
    @staticmethod
    def _build_urgency_section(assessment: TriageAssessment) -> str:
        red_flags_text = ", ".join(assessment.red_flags) if assessment.red_flags else "None"
        
        return f"""
⚡ URGENCY ASSESSMENT:
   Score: {assessment.urgency_score}/10 {assessment.urgency_color}
   Category: {assessment.urgency_category}
   Red Flags: {red_flags_text}
"""
    
    @staticmethod
    def _build_risks_section(assessment: TriageAssessment) -> str:
        risks_list = "\n   ".join(f"• {risk}" for risk in assessment.potential_risks)
        return f"""
⚠️ POTENTIAL RISKS:
   {risks_list}
"""
    
    @staticmethod
    def _build_facilities_section(facilities: List[Facility]) -> str:
        if not facilities:
            return "\n🏥 RECOMMENDED FACILITIES:\n   No facilities found in the area.\n"
        
        facilities_text = "\n\n".join(
            f"   {i+1}. {fac.name}\n"
            f"      📍 {fac.distance_km} km • {fac.estimated_travel_time}\n"
            f"      🏥 {fac.type.title()} • {', '.join(fac.specialties[:2])}\n"
            f"      📞 {fac.phone}\n"
            f"      🗺️ {fac.map_link}"
            for i, fac in enumerate(facilities)
        )
        
        return f"""
🏥 RECOMMENDED FACILITIES:

{facilities_text}
"""
    
    @staticmethod
    def _build_footer(timestamp: datetime) -> str:
        return f"""
⏰ Generated: {timestamp.strftime('%Y-%m-%d %H:%M:%S')}
🤖 Powered by Arovia v1.0

⚠️ MEDICAL DISCLAIMER:
This is a triage support tool and does NOT provide medical diagnoses
or treatment recommendations. This assessment should not replace
consultation with qualified healthcare professionals.

In case of emergency, call 108 immediately.
"""
```

---


### 4. API Design

#### 4.1 API Endpoints

**Base URL:** `http://localhost:8000/api/v1`

**4.1.1 Health Check**
```
GET /health
Response: 200 OK
{
  "status": "healthy",
  "version": "1.0.0",
  "timestamp": "2026-02-15T10:30:00Z"
}
```

**4.1.2 Triage Assessment**
```
POST /triage
Content-Type: application/json

Request Body:
{
  "symptoms": "I have severe chest pain radiating to my left arm",
  "age": 45,
  "gender": "male"
}

Response: 200 OK
{
  "assessment": {
    "chief_complaint": "Severe chest pain with radiation",
    "symptoms": ["chest pain", "pain radiating to arm"],
    "urgency_score": 10,
    "urgency_category": "EMERGENCY",
    "red_flags": ["EMERGENCY: cardiac", "Chest pain with radiation"],
    "potential_risks": [
      "Acute Myocardial Infarction",
      "Unstable Angina",
      "Pulmonary Embolism"
    ],
    "recommended_specialty": "Cardiology / Emergency Medicine",
    "reasoning": "Chest pain with radiation is a classic sign of cardiac emergency"
  },
  "processing_time_ms": 1234
}
```

**4.1.3 Voice Transcription**
```
POST /voice/transcribe
Content-Type: multipart/form-data

Request:
- audio: <audio file>
- language: "hi" (optional)

Response: 200 OK
{
  "text": "मुझे सीने में दर्द हो रहा है",
  "language": "hi",
  "confidence": 0.92,
  "processing_time_ms": 2100
}
```

**4.1.4 Facility Search**
```
POST /facilities/search
Content-Type: application/json

Request Body:
{
  "location": "Connaught Place, New Delhi",
  "radius_km": 10,
  "specialty": "cardiology",
  "urgency_score": 10
}

Response: 200 OK
{
  "facilities": [
    {
      "name": "AIIMS Cardiac Emergency",
      "type": "hospital",
      "distance_km": 2.3,
      "estimated_travel_time": "7 min",
      "specialties": ["Cardiology", "Emergency Medicine"],
      "phone": "+91-11-26588500",
      "address": "Ansari Nagar, New Delhi",
      "map_link": "https://www.google.com/maps?q=28.5672,77.2100",
      "latitude": 28.5672,
      "longitude": 77.2100
    }
  ],
  "user_location": {
    "latitude": 28.6139,
    "longitude": 77.2090
  }
}
```

**4.1.5 Generate Referral Note**
```
POST /referral/generate
Content-Type: application/json

Request Body:
{
  "assessment": { <TriageAssessment object> },
  "facilities": [ <Facility objects> ]
}

Response: 200 OK
{
  "referral_note": "<formatted referral note text>",
  "format": "text/plain"
}
```

**4.1.6 Complete Triage Flow**
```
POST /triage/complete
Content-Type: application/json

Request Body:
{
  "symptoms": "I have fever and cough for 3 days",
  "location": "Mumbai, Maharashtra",
  "radius_km": 10
}

Response: 200 OK
{
  "assessment": { <TriageAssessment> },
  "facilities": [ <Facility objects> ],
  "referral_note": "<formatted note>",
  "processing_time_ms": 4500
}
```

#### 4.2 Error Responses

**Standard Error Format:**
```json
{
  "error": {
    "code": "INVALID_INPUT",
    "message": "Symptoms field is required",
    "details": {
      "field": "symptoms",
      "constraint": "min_length"
    }
  },
  "timestamp": "2026-02-15T10:30:00Z"
}
```

**Error Codes:**
- `INVALID_INPUT` (400): Invalid request parameters
- `TRANSCRIPTION_FAILED` (422): Audio transcription error
- `LOCATION_NOT_FOUND` (404): Could not geocode location
- `LLM_ERROR` (503): LLM service unavailable
- `RATE_LIMIT_EXCEEDED` (429): Too many requests
- `INTERNAL_ERROR` (500): Unexpected server error

---

### 5. Data Flow Diagrams

#### 5.1 Text-Based Triage Flow

```
User Input (Text)
    │
    ▼
┌─────────────────────┐
│  Input Validation   │
│  - Length check     │
│  - Sanitization     │
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│ Emergency Detection │
│  - Keyword match    │
└──────────┬──────────┘
           │
           ├─── Emergency? ──► Set urgency = 10
           │                   Add red flag
           ▼
┌─────────────────────┐
│   Triage Agent      │
│  - LLM analysis     │
│  - Structured output│
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│  Facility Matching  │
│  - Geocode location │
│  - OSM query        │
│  - Distance calc    │
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│ Referral Generator  │
│  - Format note      │
│  - Add disclaimer   │
└──────────┬──────────┘
           │
           ▼
    Return to User
```

#### 5.2 Voice-Based Triage Flow

```
User Input (Audio)
    │
    ▼
┌─────────────────────┐
│  Audio Validation   │
│  - Format check     │
│  - Size check       │
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│ Whisper Transcribe  │
│  - STT processing   │
│  - Language detect  │
└──────────┬──────────┘
           │
           ▼
    Transcribed Text
           │
           ▼
   [Continue with Text Flow]
```

---

### 6. Prompt Engineering

#### 6.1 Triage System Prompt

```python
TRIAGE_SYSTEM_PROMPT = """You are an expert medical triage assistant working in India's public health system. Your role is to assess patient symptoms and provide structured triage information.

CRITICAL INSTRUCTIONS:
1. Analyze the patient's symptoms carefully
2. Identify the chief complaint (primary reason for visit)
3. List all mentioned symptoms
4. Assign an urgency score from 1-10:
   - 1-3: Routine, non-urgent (can wait days)
   - 4-6: Urgent (should be seen within 24 hours)
   - 7-10: Emergency (immediate medical attention required)

5. Identify RED FLAGS (life-threatening symptoms):
   - Cardiac: chest pain, severe palpitations, pain radiating to arm/jaw
   - Neurological: stroke symptoms, seizures, loss of consciousness
   - Respiratory: severe breathing difficulty, choking, blue lips
   - Trauma: severe bleeding, head injury, broken bones
   - Other: severe abdominal pain, pregnancy complications

6. List potential medical conditions or risks
7. Recommend appropriate medical specialty

IMPORTANT SAFETY RULES:
- NEVER provide a diagnosis - only triage assessment
- ALWAYS err on the side of caution
- For any life-threatening symptoms, assign urgency score of 9-10
- Be culturally sensitive to Indian context
- Use clear, simple language

Output your assessment in the following JSON format:
{
  "chief_complaint": "Primary symptom description",
  "symptoms": ["symptom1", "symptom2"],
  "urgency_score": 7,
  "red_flags": ["red flag 1", "red flag 2"],
  "potential_risks": ["condition 1", "condition 2"],
  "recommended_specialty": "Specialty name",
  "reasoning": "Brief explanation for urgency score"
}
"""
```

#### 6.2 Few-Shot Examples

```python
TRIAGE_EXAMPLES = [
    {
        "input": "I have a mild headache since this morning",
        "output": {
            "chief_complaint": "Mild headache",
            "symptoms": ["headache"],
            "urgency_score": 2,
            "red_flags": [],
            "potential_risks": ["Tension headache", "Dehydration", "Eye strain"],
            "recommended_specialty": "General Medicine",
            "reasoning": "Mild, recent onset headache without red flags is typically non-urgent"
        }
    },
    {
        "input": "Severe chest pain for 30 minutes, radiating to left arm",
        "output": {
            "chief_complaint": "Severe chest pain with radiation",
            "symptoms": ["chest pain", "pain radiating to arm"],
            "urgency_score": 10,
            "red_flags": ["Chest pain with radiation", "Possible cardiac event"],
            "potential_risks": ["Acute Myocardial Infarction", "Unstable Angina"],
            "recommended_specialty": "Cardiology / Emergency Medicine",
            "reasoning": "Classic presentation of cardiac emergency requiring immediate care"
        }
    }
]
```

---

### 7. Security Design

#### 7.1 Input Validation & Sanitization

```python
from pydantic import BaseModel, validator, Field
import re

class TriageRequest(BaseModel):
    """Validated triage request"""
    
    symptoms: str = Field(
        min_length=10,
        max_length=2000,
        description="Patient symptom description"
    )
    age: Optional[int] = Field(
        ge=0, le=120,
        default=None,
        description="Patient age"
    )
    gender: Optional[str] = Field(
        default=None,
        description="Patient gender"
    )
    
    @validator('symptoms')
    def sanitize_symptoms(cls, v):
        """Remove potentially harmful content"""
        # Remove HTML tags
        v = re.sub(r'<[^>]+>', '', v)
        # Remove SQL-like patterns
        v = re.sub(r'(DROP|DELETE|INSERT|UPDATE|SELECT)\s', '', v, flags=re.IGNORECASE)
        # Remove script tags
        v = re.sub(r'<script.*?</script>', '', v, flags=re.IGNORECASE)
        return v.strip()
    
    @validator('gender')
    def validate_gender(cls, v):
        """Validate gender input"""
        if v is not None:
            allowed = ['male', 'female', 'other', 'prefer_not_to_say']
            if v.lower() not in allowed:
                raise ValueError(f'Gender must be one of: {allowed}')
        return v
```

#### 7.2 Rate Limiting

```python
from fastapi import Request, HTTPException
from slowapi import Limiter, _rate_limit_exceeded_handler
from slowapi.util import get_remote_address

limiter = Limiter(key_func=get_remote_address)

@app.post("/triage")
@limiter.limit("10/minute")  # 10 requests per minute per IP
async def triage_endpoint(request: Request, triage_req: TriageRequest):
    """Rate-limited triage endpoint"""
    pass
```

#### 7.3 API Key Management

```python
from pydantic_settings import BaseSettings

class Settings(BaseSettings):
    """Environment-based configuration"""
    
    groq_api_key: str
    osm_api_key: Optional[str] = None
    environment: str = "development"
    log_level: str = "INFO"
    
    class Config:
        env_file = ".env"
        case_sensitive = False

# Usage
settings = Settings()
groq_client = ChatGroq(api_key=settings.groq_api_key)
```

#### 7.4 CORS Configuration

```python
from fastapi.middleware.cors import CORSMiddleware

app.add_middleware(
    CORSMiddleware,
    allow_origins=["http://localhost:5173"],  # React dev server
    allow_credentials=True,
    allow_methods=["GET", "POST"],
    allow_headers=["*"],
)
```

---

### 8. Error Handling Strategy

#### 8.1 Exception Hierarchy

```python
class AroviaException(Exception):
    """Base exception for Arovia"""
    pass

class TriageError(AroviaException):
    """Triage processing error"""
    pass

class VoiceProcessingError(AroviaException):
    """Voice transcription error"""
    pass

class LocationError(AroviaException):
    """Geolocation error"""
    pass

class LLMError(AroviaException):
    """LLM service error"""
    pass
```

#### 8.2 Global Exception Handler

```python
from fastapi import FastAPI, Request
from fastapi.responses import JSONResponse

@app.exception_handler(AroviaException)
async def arovia_exception_handler(request: Request, exc: AroviaException):
    """Handle Arovia-specific exceptions"""
    return JSONResponse(
        status_code=500,
        content={
            "error": {
                "code": exc.__class__.__name__,
                "message": str(exc),
                "timestamp": datetime.now().isoformat()
            }
        }
    )

@app.exception_handler(Exception)
async def general_exception_handler(request: Request, exc: Exception):
    """Handle unexpected exceptions"""
    # Log the error
    logger.error(f"Unexpected error: {exc}", exc_info=True)
    
    return JSONResponse(
        status_code=500,
        content={
            "error": {
                "code": "INTERNAL_ERROR",
                "message": "An unexpected error occurred",
                "timestamp": datetime.now().isoformat()
            }
        }
    )
```

#### 8.3 Graceful Degradation

```python
class TriageService:
    """Triage service with fallback mechanisms"""
    
    def assess_with_fallback(self, symptoms: str) -> TriageAssessment:
        """Attempt triage with fallback to rule-based system"""
        try:
            # Primary: LLM-based assessment
            return self.llm_assess(symptoms)
        except LLMError as e:
            logger.warning(f"LLM failed, using rule-based fallback: {e}")
            # Fallback: Rule-based assessment
            return self.rule_based_assess(symptoms)
    
    def rule_based_assess(self, symptoms: str) -> TriageAssessment:
        """Simple rule-based triage as fallback"""
        is_emergency, category = EmergencyDetector().detect(symptoms)
        
        if is_emergency:
            return TriageAssessment(
                chief_complaint=symptoms[:100],
                symptoms=[symptoms],
                urgency_score=10,
                red_flags=[f"Emergency detected: {category}"],
                potential_risks=["Requires immediate medical evaluation"],
                recommended_specialty="Emergency Medicine"
            )
        else:
            return TriageAssessment(
                chief_complaint=symptoms[:100],
                symptoms=[symptoms],
                urgency_score=5,
                red_flags=[],
                potential_risks=["Requires medical evaluation"],
                recommended_specialty="General Medicine"
            )
```

---

### 9. Testing Strategy

#### 9.1 Unit Tests

```python
import pytest
from agents.triage_agent import TriageAgent, EmergencyDetector

class TestEmergencyDetector:
    """Test emergency detection logic"""
    
    def test_cardiac_emergency_detection(self):
        detector = EmergencyDetector()
        is_emergency, category = detector.detect("I have severe chest pain")
        assert is_emergency is True
        assert category == "cardiac"
    
    def test_no_emergency_detection(self):
        detector = EmergencyDetector()
        is_emergency, category = detector.detect("I have a mild headache")
        assert is_emergency is False
        assert category is None
    
    def test_case_insensitive_detection(self):
        detector = EmergencyDetector()
        is_emergency, _ = detector.detect("CHEST PAIN")
        assert is_emergency is True


class TestTriageAgent:
    """Test triage agent"""
    
    @pytest.fixture
    def agent(self):
        return TriageAgent()
    
    def test_urgency_scoring(self, agent):
        assessment = agent.assess("Mild headache since morning")
        assert 1 <= assessment.urgency_score <= 10
    
    def test_emergency_override(self, agent):
        assessment = agent.assess("Severe chest pain radiating to arm")
        assert assessment.urgency_score == 10
        assert len(assessment.red_flags) > 0
```

#### 9.2 Integration Tests

```python
from fastapi.testclient import TestClient
from app import app

client = TestClient(app)

class TestTriageAPI:
    """Test triage API endpoints"""
    
    def test_triage_endpoint_success(self):
        response = client.post(
            "/api/v1/triage",
            json={"symptoms": "I have fever and cough for 3 days"}
        )
        assert response.status_code == 200
        data = response.json()
        assert "assessment" in data
        assert "urgency_score" in data["assessment"]
    
    def test_triage_endpoint_validation(self):
        response = client.post(
            "/api/v1/triage",
            json={"symptoms": ""}  # Empty symptoms
        )
        assert response.status_code == 422  # Validation error
```

#### 9.3 Clinical Validation Tests

```python
CLINICAL_TEST_CASES = [
    {
        "name": "Acute MI",
        "input": "Crushing chest pain for 20 minutes, sweating, nausea",
        "expected_urgency": 10,
        "expected_red_flags": True
    },
    {
        "name": "Stroke",
        "input": "Sudden face drooping, arm weakness, slurred speech",
        "expected_urgency": 10,
        "expected_red_flags": True
    },
    {
        "name": "Common cold",
        "input": "Runny nose and mild cough for 2 days",
        "expected_urgency_range": (1, 3),
        "expected_red_flags": False
    }
]

class TestClinicalAccuracy:
    """Validate against clinical scenarios"""
    
    @pytest.mark.parametrize("test_case", CLINICAL_TEST_CASES)
    def test_clinical_scenario(self, test_case):
        agent = TriageAgent()
        assessment = agent.assess(test_case["input"])
        
        if "expected_urgency" in test_case:
            assert assessment.urgency_score == test_case["expected_urgency"]
        
        if "expected_urgency_range" in test_case:
            min_u, max_u = test_case["expected_urgency_range"]
            assert min_u <= assessment.urgency_score <= max_u
        
        if test_case["expected_red_flags"]:
            assert len(assessment.red_flags) > 0
        else:
            assert len(assessment.red_flags) == 0
```

---

### 10. Deployment Architecture

#### 10.1 Development Environment

```
┌─────────────────────────────────────┐
│      Developer Machine              │
│                                     │
│  ┌──────────┐    ┌──────────┐     │
│  │  FastAPI │    │  React   │     │
│  │  :8000   │    │  :5173   │     │
│  └──────────┘    └──────────┘     │
│                                     │
│  External APIs:                     │
│  - Groq Cloud (LLM)                │
│  - OpenStreetMap                    │
└─────────────────────────────────────┘
```

#### 10.2 Production Architecture (Future)

```
┌─────────────────────────────────────────────────┐
│              Load Balancer (Nginx)              │
└────────────┬────────────────────────────────────┘
             │
    ┌────────┴────────┐
    │                 │
┌───▼────┐      ┌────▼───┐
│FastAPI │      │FastAPI │
│Instance│      │Instance│
│   1    │      │   2    │
└───┬────┘      └────┬───┘
    │                │
    └────────┬───────┘
             │
    ┌────────▼────────┐
    │  Redis Cache    │
    │  (Optional)     │
    └─────────────────┘
```

---

### 11. Performance Optimization

#### 11.1 Caching Strategy

```python
from functools import lru_cache
import hashlib

class CachedTriageAgent:
    """Triage agent with response caching"""
    
    def __init__(self):
        self.agent = TriageAgent()
    
    @lru_cache(maxsize=1000)
    def assess_cached(self, symptoms_hash: str, symptoms: str) -> TriageAssessment:
        """Cache triage assessments for identical inputs"""
        return self.agent.assess(symptoms)
    
    def assess(self, symptoms: str) -> TriageAssessment:
        """Assess with caching"""
        symptoms_hash = hashlib.md5(symptoms.encode()).hexdigest()
        return self.assess_cached(symptoms_hash, symptoms)
```

#### 11.2 Async Processing

```python
import asyncio
from typing import Tuple

class AsyncTriageService:
    """Async triage service for parallel processing"""
    
    async def complete_triage(
        self,
        symptoms: str,
        location: str
    ) -> Tuple[TriageAssessment, List[Facility]]:
        """Process triage and facility search in parallel"""
        
        # Run triage and geocoding in parallel
        triage_task = asyncio.create_task(self._async_triage(symptoms))
        geocode_task = asyncio.create_task(self._async_geocode(location))
        
        assessment, coords = await asyncio.gather(triage_task, geocode_task)
        
        # Then search facilities
        facilities = await self._async_facility_search(
            coords, 
            assessment.urgency_score
        )
        
        return assessment, facilities
```

---

### 12. Monitoring & Observability

#### 12.1 Logging Strategy

```python
import logging
from pythonjsonlogger import jsonlogger

# Configure structured logging
logger = logging.getLogger("arovia")
handler = logging.StreamHandler()
formatter = jsonlogger.JsonFormatter()
handler.setFormatter(formatter)
logger.addHandler(handler)
logger.setLevel(logging.INFO)

# Usage
logger.info(
    "Triage completed",
    extra={
        "urgency_score": assessment.urgency_score,
        "processing_time_ms": processing_time,
        "emergency_detected": is_emergency
    }
)
```

#### 12.2 Metrics Collection

```python
from prometheus_client import Counter, Histogram

# Define metrics
triage_requests = Counter('triage_requests_total', 'Total triage requests')
triage_duration = Histogram('triage_duration_seconds', 'Triage processing time')
emergency_detections = Counter('emergency_detections_total', 'Emergency cases detected')

# Usage
@triage_duration.time()
def process_triage(symptoms: str):
    triage_requests.inc()
    assessment = agent.assess(symptoms)
    if assessment.urgency_score >= 7:
        emergency_detections.inc()
    return assessment
```

---

**Document Version:** 1.0  
**Last Updated:** 2026-02-15  
**Status:** Draft for Review  
**Next Review:** Before implementation kickoff
