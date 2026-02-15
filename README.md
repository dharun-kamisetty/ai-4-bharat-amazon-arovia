# 🏥 Arovia - AI Health Desk Agent

> Intelligent triage assistant for India's public health system

[![Python](https://img.shields.io/badge/Python-3.11+-blue.svg)](https://www.python.org/downloads/)
[![LangChain](https://img.shields.io/badge/LangChain-Latest-green.svg)](https://github.com/langchain-ai/langchain)
[![Groq](https://img.shields.io/badge/Groq-Llama%203.3%2070B-purple.svg)](https://groq.com)

## 💡 The Idea

Arovia is an AI-powered triage agent that serves as the first point of contact in healthcare facilities. It addresses India's healthcare access crisis (1:1,445 doctor-to-patient ratio, 2-4 hour wait times) by providing instant, intelligent symptom assessment.

The system analyzes patient symptoms through text or voice, detects emergencies, assigns urgency scores, and matches patients to appropriate nearby facilities with structured referral notes—all in under 5 seconds.

Key capabilities:
- Emergency detection with immediate escalation protocols
- Medical urgency scoring (1-10 scale) using validated protocols
- Multilingual voice interface (Hindi, English, Indic languages)
- Geolocation-based facility matching with specialty filtering
- Medical-grade referral documentation

## 🏗️ Implementation Architecture

### System Flow

```
User Input (Text/Voice)
    ↓
[Voice Processing] → Whisper-Large STT → Transcribed Text
    ↓
[Triage Agent] → Llama 3.3 70B + LangChain
    ├─ Symptom extraction & analysis
    ├─ Emergency keyword detection
    ├─ Urgency scoring (1-10)
    ├─ Red flag identification
    └─ Structured output (Pydantic)
    ↓
[Facility Matcher] → OpenStreetMap API
    ├─ Geocode user location
    ├─ Search nearby clinics (radius-based)
    ├─ Filter by specialty
    └─ Calculate distances
    ↓
[Referral Generator] → Medical-grade documentation
    └─ Output: Downloadable referral note
```

### Core Components

#### 1. Voice Processing Layer
```python
# Whisper-Large for multilingual speech recognition
# Supports: Hindi, English, Telugu, Tamil
# Handles accents and background noise

from openai import whisper

def transcribe_audio(audio_file):
    model = whisper.load_model("large")
    result = model.transcribe(audio_file, language="hi")  # Auto-detect
    return result["text"]
```

#### 2. Triage Intelligence Engine
```python
# LangChain + Llama 3.3 70B via Groq
# Structured output using Pydantic models

from langchain_groq import ChatGroq
from langchain.output_parsers import PydanticOutputParser

class TriageAssessment(BaseModel):
    chief_complaint: str
    symptoms: List[str]
    urgency_score: int  # 1-10
    red_flags: List[str]
    potential_risks: List[str]
    recommended_specialty: str

llm = ChatGroq(model="llama-3.3-70b-versatile", temperature=0.1)
parser = PydanticOutputParser(pydantic_object=TriageAssessment)

# Prompt engineering with medical protocols
triage_prompt = """
You are a medical triage assistant. Analyze symptoms and provide:
1. Chief complaint identification
2. Urgency score (1=routine, 10=life-threatening)
3. Red flag detection (cardiac, neuro, respiratory, trauma)
4. Recommended specialty

Patient input: {symptoms}
{format_instructions}
"""
```

#### 3. Emergency Detection System
```python
# Rule-based + LLM hybrid approach
# Immediate escalation for critical keywords

EMERGENCY_KEYWORDS = {
    "cardiac": ["chest pain", "heart attack", "crushing pressure"],
    "neurological": ["stroke", "face drooping", "slurred speech"],
    "respiratory": ["can't breathe", "choking", "blue lips"],
    "trauma": ["severe bleeding", "head injury", "unconscious"]
}

def detect_emergency(text: str) -> bool:
    text_lower = text.lower()
    for category, keywords in EMERGENCY_KEYWORDS.items():
        if any(keyword in text_lower for keyword in keywords):
            return True, category
    return False, None

# If emergency detected → Urgency = 10, trigger 108 alert
```

#### 4. Facility Matching Engine
```python
# OpenStreetMap + Geopy for location services

from geopy.geocoders import Nominatim
from geopy.distance import geodesic

def find_nearby_clinics(user_location: str, radius_km: int = 10, 
                        specialty: str = None):
    # Geocode user location
    geolocator = Nominatim(user_agent="arovia")
    user_coords = geolocator.geocode(user_location)
    
    # Query OSM for healthcare facilities
    query = f"""
    [out:json];
    (
      node["amenity"="clinic"](around:{radius_km*1000},
           {user_coords.latitude},{user_coords.longitude});
      node["amenity"="hospital"](around:{radius_km*1000},
           {user_coords.latitude},{user_coords.longitude});
    );
    out body;
    """
    
    # Calculate distances and sort
    facilities = query_osm(query)
    for facility in facilities:
        facility['distance'] = geodesic(
            (user_coords.latitude, user_coords.longitude),
            (facility['lat'], facility['lon'])
        ).km
    
    return sorted(facilities, key=lambda x: x['distance'])[:3]
```

#### 5. Referral Note Generator
```python
# Medical-compliant documentation format

def generate_referral_note(assessment: TriageAssessment, 
                           facilities: List[dict]) -> str:
    note = f"""
    ╔════════════════════════════════════════════════════════╗
    ║              PATIENT REFERRAL DOCUMENTATION            ║
    ╚════════════════════════════════════════════════════════╝
    
    🩺 CLINICAL SUMMARY:
       Chief Complaint: {assessment.chief_complaint}
       Symptoms: {', '.join(assessment.symptoms)}
    
    ⚡ URGENCY ASSESSMENT:
       Score: {assessment.urgency_score}/10 {'🔴' if score >= 7 else '🟡' if score >= 4 else '🟢'}
       Red Flags: {', '.join(assessment.red_flags) or 'None'}
    
    ⚠️ POTENTIAL RISKS:
       {chr(10).join(f'• {risk}' for risk in assessment.potential_risks)}
    
    🏥 RECOMMENDED FACILITIES:
       {format_facilities(facilities)}
    
    ⏰ Generated: {datetime.now().strftime('%Y-%m-%d %H:%M')}
    🤖 Powered by Arovia v1.0
    
    ⚠️ DISCLAIMER: This is a triage support tool, not a medical diagnosis.
    """
    return note
```

### Technology Stack

| Layer | Technology | Purpose |
|-------|-----------|---------|
| LLM | Llama 3.3 70B (Groq) | Medical reasoning, urgency assessment |
| Orchestration | LangChain | Agent coordination, structured outputs |
| Speech-to-Text | Whisper-Large | Multilingual voice input |
| Geolocation | OpenStreetMap + Geopy | Facility search and mapping |
| Frontend | React + Vite + Tailwind | Web interface |
| Backend | FastAPI | API endpoints |
| Validation | Pydantic | Data models and schemas |
| Package Manager | uv | Dependency management |

---

## 🚀 Quick Start

### Prerequisites
```bash
python --version  # 3.11+
node --version    # 18+
```

### Installation

```bash
# Clone repository
git clone https://github.com/your-team/arovia.git
cd arovia

# Install dependencies
uv pip install -r requirements.txt
cd frontend && npm install && cd ..

# Configure environment
cp .env.example .env
# Add your GROQ_API_KEY to .env

# Run application
./run_frontend.py &
./run_api.py &
```

### Environment Variables
```bash
GROQ_API_KEY=gsk_your_groq_api_key_here
```

---

## 🛡️ Safety & Compliance

### Emergency Detection
Rule-based keyword matching + LLM analysis for immediate escalation:
- Cardiac: chest pain, heart attack, crushing pressure
- Neurological: stroke, face drooping, slurred speech
- Respiratory: can't breathe, choking, blue lips
- Trauma: severe bleeding, head injury, unconscious

Any emergency keyword → Urgency = 10 → Immediate 108 alert

### Medical Disclaimer
Every output includes: "Arovia is a triage support tool and does NOT provide medical diagnoses. This assessment should not replace consultation with qualified healthcare professionals."

### Data Privacy
- No storage of personal health information
- No user authentication required
- Session-based processing only
- Compliant with India's Digital Personal Data Protection Act 2023

---

## 🛠️ Project Structure

```
arovia/
├── agents/
│   ├── triage_agent.py            # Core triage logic with LangChain
│   └── groq_client.py             # Groq API client
├── models/
│   └── schemas.py                 # Pydantic models for structured outputs
├── prompts/
│   └── triage_prompts.py          # Medical triage prompt templates
├── utils/
│   ├── whisper_client.py          # Speech-to-text integration
│   └── facility_matcher.py        # Geolocation and clinic search
├── frontend/
│   ├── src/
│   │   ├── components/            # React components
│   │   ├── App.tsx                # Main app component
│   │   └── main.tsx               # Entry point
│   ├── package.json
│   └── vite.config.ts
├── tests/
│   ├── test_triage.py
│   └── test_golden_dataset.py
├── app.py                         # Main application
├── requirements.txt
└── README.md
```

## 📦 Dependencies

```txt
# Core
fastapi>=0.100.0
uvicorn>=0.22.0
langchain>=0.1.0
langchain-groq>=0.1.0
groq>=0.4.0

# Data & Validation
pydantic>=2.0.0
python-dotenv>=1.0.0

# Speech & Geolocation
openai-whisper>=20230918
sounddevice>=0.4.6
geopy>=2.4.0
folium>=0.15.0

# Development
pytest>=7.4.0
black>=23.0.0
```
