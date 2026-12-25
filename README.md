# Visual Scene Causality Engine (SceneCause AI)

### AI-Powered Visual Scene Understanding, Event Detection, and Causal Relationship Analysis

<p align="center">

**Transform Images into Structured Events, Causal Relationships, and Predicted Event Sequences.**

</p>

---

## 1. Project Overview

**Visual Scene Causality Engine**, also known as **SceneCause AI**, is an AI-powered visual intelligence application designed to understand images beyond their visible objects and basic descriptions.

Traditional image recognition systems primarily focus on identifying objects, people, and activities within an image. However, understanding a visual scene requires deeper reasoning about what is happening, how different entities interact, why an event might have occurred, and what could happen next.

SceneCause AI addresses this challenge by combining multimodal vision capabilities, structured event extraction, causal reasoning, and event sequence prediction.

The application accepts an image as input and uses Google's Gemini Vision API to analyze the scene, identify entities and actions, extract meaningful events, infer possible cause-and-effect relationships, and construct a structured representation of the scene.

The generated analysis is presented through an interactive React dashboard featuring event timelines, causal relationship graphs, interaction cards, and predicted event sequences.

The project is designed as a practical AI/ML portfolio application demonstrating how Generative AI and multimodal reasoning can be integrated into a complete full-stack software system.

### Core Concept

**Image → Scene Understanding → Event Extraction → Interaction Detection → Causal Reasoning → Event Sequence Prediction → Structured Results**

---

## 2. Problem Statement

Understanding a visual scene involves more than recognizing individual objects.

Consider an image containing a person, a football, and a goalpost.

A basic image recognition system might identify:

- Person
- Football
- Goalpost
- Football field

However, a more intelligent system should attempt to understand:

- What activity is taking place?
- Which entities are interacting?
- What action is being performed?
- What might have caused the observed situation?
- What effects might result from the action?
- What sequence of events could explain the scene?

SceneCause AI aims to bridge this gap by transforming visual information into structured, explainable event representations.

### Challenges Addressed

1. Object and entity identification.
2. Visual activity and action understanding.
3. Event extraction from image context.
4. Entity interaction detection.
5. Cause-and-effect relationship inference.
6. Temporal ordering of possible events.
7. Structured representation of visual reasoning.
8. Persistent storage and retrieval of analysis results.

---

## 3. Project Objectives

The primary objectives are:

- Build an AI-powered visual scene analysis application.
- Integrate Gemini Vision for multimodal image understanding.
- Identify important entities, activities, and events.
- Extract structured event information from visual descriptions.
- Detect relationships and interactions between entities.
- Infer plausible causal relationships.
- Predict possible event sequences.
- Represent event dependencies through a causality graph.
- Visualize event progression through an interactive timeline.
- Store analysis results in a relational SQLite database.
- Provide an intuitive React-based user interface.
- Develop a complete, modular, and maintainable full-stack application.

---

## 4. Key Features

### 4.1 AI-Powered Image Understanding

Users can upload an image and receive an AI-generated interpretation of its visual content.

The Gemini Vision API analyzes:

- Objects and entities.
- People and their activities.
- Environmental context.
- Visible actions.
- Spatial relationships.
- Important scene details.

### 4.2 Scene Description Generation

The system generates a natural-language explanation describing the overall visual scene.

Example:

"A person is standing on a football field and appears to be kicking a football toward a goalpost."

The description provides contextual information for subsequent event extraction and reasoning.

### 4.3 Event Extraction

The application converts scene descriptions into structured events.

Example:

| Event ID | Event | Description |
|---|---|---|
| E1 | Person approaches ball | A person moves toward a football. |
| E2 | Person kicks ball | The person makes contact with the football. |
| E3 | Ball moves forward | The football travels away from the person. |
| E4 | Ball approaches goal | The ball moves toward the goalpost. |

Events are organized into a meaningful representation for further analysis.

### 4.4 Interaction Detection

The system identifies interactions between entities in the visual scene.

Examples:

- Person interacting with a ball.
- Person holding an object.
- Vehicle approaching another vehicle.
- Dog chasing a ball.
- Person opening a door.

Each interaction can contain:

- Subject.
- Object.
- Action.
- Interaction description.

### 4.5 Causal Relationship Analysis

One of the primary features of SceneCause AI is identifying possible cause-and-effect relationships.

Example:

**Cause:** A person kicks a football.

**Effect:** The football moves forward.

The system attempts to identify relationships between extracted events and represents them as directed connections.

Important: A single image does not establish the complete history of an event. Therefore, inferred causes and effects are treated as plausible interpretations rather than verified facts.

### 4.6 Event Sequence Prediction

The application generates a plausible sequence of events based on the visual context.

Example:

1. A person approaches the football.
2. The person prepares to kick.
3. The person kicks the football.
4. The football moves forward.
5. The football approaches the goalpost.

The predicted sequence represents an AI-generated interpretation, not an observation of actual video frames.

### 4.7 Interactive Causality Graph

The frontend provides a visual representation of relationships between events.

Example:

Person approaches ball → Person kicks ball → Ball moves forward → Ball approaches goal

The graph helps users understand the relationships between individual events.

### 4.8 Event Timeline Visualization

Extracted events are displayed in an ordered timeline.

Users can examine:

- Event names.
- Event descriptions.
- Event order.
- Event relationships.
- Predicted progression.

### 4.9 Analysis History

Every successfully stored analysis can be retrieved later.

The history module supports:

- Viewing previous analyses.
- Opening individual analysis results.
- Reviewing extracted events.
- Reviewing causal relationships.
- Reviewing predicted sequences.
- Deleting unwanted analysis records.

### 4.10 Modern User Interface

The React frontend is designed with a modern dark interface.

Design characteristics include:

- Dark visual theme.
- Glassmorphism-inspired cards.
- Purple and blue gradient accents.
- Responsive layouts.
- Drag-and-drop image uploading.
- Image previews.
- Interactive analysis dashboards.
- Animated loading states.
- Smooth page transitions.
- Clear visual hierarchy.

---

## 5. Technology Stack

### Backend Technologies

| Technology | Purpose |
|---|---|
| Python 3.11+ | Primary backend programming language |
| FastAPI | REST API framework |
| Uvicorn | ASGI application server |
| Pydantic | Data validation and serialization |
| SQLite | Relational database |
| SQL | Database queries |
| Pillow | Image processing |
| python-dotenv | Environment configuration |
| Google Gemini API | Multimodal AI analysis |
| python-multipart | Image upload handling |

### Frontend Technologies

| Technology | Purpose |
|---|---|
| React | Frontend application |
| Vite | Frontend build tool |
| JavaScript | Application logic |
| Tailwind CSS | UI styling |
| Axios | HTTP communication |
| React Router | Application routing |
| Framer Motion | Animations |
| Lucide React | Icons |
| Recharts | Data visualization |

### AI and Reasoning Technologies

| Technology | Purpose |
|---|---|
| Gemini Vision API | Image understanding |
| Prompt Engineering | Structured reasoning instructions |
| Event Extraction | Identifying scene events |
| Causal Reasoning | Inferring cause-and-effect relationships |
| Sequence Prediction | Generating plausible event progression |
| Structured JSON | Standardized AI responses |

### Database

SQLite is used to store analysis information, extracted events, causal relationships, interactions, and predicted sequences.

### Development Tools

- Visual Studio Code
- Git
- GitHub
- Postman
- Python Virtual Environment
- Node.js and npm

---

## 6. System Architecture

The application follows a modular full-stack architecture.

```text
                 USER
                   |
                   |
             React Frontend
                   |
                   |
          Image Upload Interface
                   |
                   |
              Axios API
                   |
                   |
             FastAPI Server
                   |
                   |
             Upload Route
                   |
                   |
             Image Validation
                   |
                   |
           Gemini Vision Service
                   |
                   |
          Scene Description
                   |
                   |
            Event Extraction
                   |
                   |
          Interaction Detection
                   |
                   |
            Causality Engine
                   |
                   |
           Sequence Predictor
                   |
                   |
          Structured JSON Result
                   |
                   |
              SQLite DB
                   |
                   |
          Analysis Result API
                   |
                   |
           React Dashboard
                   |
          -------------------
          |        |        |
       Events   Causality  Sequence
       Timeline   Graph     View
```

### Architecture Components

**Frontend Layer**

Responsible for user interaction, image uploading, result visualization, and analysis history.

**API Layer**

FastAPI handles incoming requests, validates uploaded data, invokes services, and returns structured responses.

**AI Service Layer**

Communicates with the Gemini API to understand images and generate structured analytical results.

**Reasoning Layer**

Processes scene information into events, interactions, causal relationships, and plausible event sequences.

**Database Layer**

Persists analysis records and their associated structured information.

---

## 7. AI Processing Pipeline

SceneCause AI uses a multi-stage processing pipeline.

### Stage 1: Image Upload

The user selects or drags an image into the upload interface.

The backend validates:

- File extension.
- MIME type.
- File size.
- Image readability.
- Supported image format.

### Stage 2: Visual Scene Understanding

The backend sends the image to the Gemini Vision API.

The AI identifies visible entities, activities, environmental context, and scene details.

Output:

```json
{
  "scene_description": "A person is kicking a football on a field.",
  "entities": [
    "Person",
    "Football",
    "Football field"
  ],
  "observations": [
    "A person is near a football.",
    "The person's leg appears extended toward the ball."
  ]
}
```

### Stage 3: Event Extraction

The scene description is converted into a collection of structured events.

Output:

```json
{
  "events": [
    {
      "event_id": "E1",
      "event_name": "Person kicks football",
      "description": "A person makes contact with a football.",
      "order_index": 1
    },
    {
      "event_id": "E2",
      "event_name": "Football moves forward",
      "description": "The football appears to move away from the person.",
      "order_index": 2
    }
  ]
}
```

### Stage 4: Interaction Detection

The application identifies relationships between entities.

Output:

```json
{
  "interactions": [
    {
      "subject": "Person",
      "object": "Football",
      "action": "Kicking",
      "description": "The person appears to interact with the football by kicking it."
    }
  ]
}
```

### Stage 5: Causal Relationship Inference

The system identifies plausible causal relationships between events.

Output:

```json
{
  "causalities": [
    {
      "cause_event": "Person kicks football",
      "effect_event": "Football moves forward",
      "confidence": 0.87,
      "explanation": "The kicking action could explain the football's movement."
    }
  ]
}
```

Confidence values are model-generated estimates and should not be interpreted as statistically calibrated probabilities.

### Stage 6: Event Sequence Prediction

The application generates a plausible sequence based on the scene context.

Output:

```json
{
  "sequence": [
    {
      "step_no": 1,
      "event_text": "Person approaches football"
    },
    {
      "step_no": 2,
      "event_text": "Person kicks football"
    },
    {
      "step_no": 3,
      "event_text": "Football moves forward"
    },
    {
      "step_no": 4,
      "event_text": "Football approaches goalpost"
    }
  ]
}
```

### Stage 7: Database Persistence

The application stores the generated analysis and its associated information in SQLite.

### Stage 8: Result Visualization

The React frontend retrieves the analysis and displays:

- Scene description.
- Extracted events.
- Entity interactions.
- Causal relationships.
- Predicted event sequence.

---

## 8. Project Folder Structure

```text
visual-scene-causality-engine/
│
├── README.md
├── .gitignore
├── .env.example
│
├── backend/
│   ├── requirements.txt
│   ├── .env
│   ├── main.py
│   ├── config.py
│   ├── database.py
│   ├── models.py
│   ├── schemas.py
│   │
│   ├── routes/
│   │   ├── __init__.py
│   │   ├── upload.py
│   │   ├── analysis.py
│   │   ├── history.py
│   │   └── health.py
│   │
│   ├── services/
│   │   ├── __init__.py
│   │   ├── gemini_service.py
│   │   ├── scene_analyzer.py
│   │   ├── event_extractor.py
│   │   ├── causality_engine.py
│   │   ├── sequence_predictor.py
│   │   └── interaction_detector.py
│   │
│   ├── utils/
│   │   ├── __init__.py
│   │   ├── image_utils.py
│   │   ├── prompt_templates.py
│   │   ├── json_parser.py
│   │   └── logger.py
│   │
│   ├── database/
│   │   ├── __init__.py
│   │   ├── db_manager.py
│   │   └── schema.sql
│   │
│   ├── uploads/
│   │   └── .gitkeep
│   │
│   └── tests/
│       ├── __init__.py
│       ├── test_api.py
│       ├── test_causality.py
│       └── test_gemini.py
│
├── frontend/
│   ├── package.json
│   ├── vite.config.js
│   ├── index.html
│   ├── .env
│   ├── .gitignore
│   │
│   ├── public/
│   │   ├── favicon.svg
│   │   └── logo.svg
│   │
│   └── src/
│       ├── main.jsx
│       ├── App.jsx
│       ├── index.css
│       │
│       ├── api/
│       │   ├── axiosConfig.js
│       │   ├── analysisApi.js
│       │   └── historyApi.js
│       │
│       ├── components/
│       │   ├── layout/
│       │   ├── ui/
│       │   ├── upload/
│       │   ├── analysis/
│       │   └── history/
│       │
│       ├── pages/
│       │   ├── HomePage.jsx
│       │   ├── AnalyzePage.jsx
│       │   ├── ResultPage.jsx
│       │   ├── HistoryPage.jsx
│       │   └── NotFoundPage.jsx
│       │
│       ├── hooks/
│       ├── context/
│       ├── styles/
│       └── utils/
│
└── database/
    ├── causality.db
    ├── schema.sql
    └── seed.sql
```

---

## 9. Database Design

SceneCause AI uses SQLite as its relational database.

The database is organized into five primary tables.

### 9.1 Analyses Table

Stores the primary information about every image analysis.

| Column | Description |
|---|---|
| id | Unique analysis identifier |
| image_path | Uploaded image location |
| scene_desc | Generated scene description |
| timestamp | Analysis creation timestamp |

### 9.2 Events Table

Stores extracted events.

| Column | Description |
|---|---|
| id | Unique event identifier |
| analysis_id | Associated analysis |
| event_name | Name of the event |
| description | Event explanation |
| order_index | Event order |

### 9.3 Causalities Table

Stores cause-and-effect relationships.

| Column | Description |
|---|---|
| id | Unique causality identifier |
| analysis_id | Associated analysis |
| cause_event | Cause event |
| effect_event | Effect event |
| confidence | Estimated confidence score |

### 9.4 Interactions Table

Stores relationships between entities.

| Column | Description |
|---|---|
| id | Unique interaction identifier |
| analysis_id | Associated analysis |
| subject | Acting entity |
| object | Target entity |
| action | Interaction type |

### 9.5 Sequences Table

Stores predicted event sequences.

| Column | Description |
|---|---|
| id | Unique sequence identifier |
| analysis_id | Associated analysis |
| step_no | Sequence position |
| event_text | Predicted event |

### Database Relationships

```text
             ANALYSES
                 |
       ---------------------
       |         |         |
     EVENTS  CAUSALITIES  INTERACTIONS
       |
    SEQUENCES
```

Each analysis can have multiple events, causal relationships, interactions, and sequence steps.

The analysis identifier connects the related records.

---

## 10. Backend API Documentation

The backend exposes RESTful endpoints through FastAPI.

Base URL:

```text
http://localhost:8000
```

### API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/upload` | Upload an image and initiate analysis |
| GET | `/api/analysis/{id}` | Retrieve complete analysis |
| GET | `/api/analysis/{id}/causality` | Retrieve causal relationships |
| GET | `/api/analysis/{id}/sequence` | Retrieve predicted sequence |
| GET | `/api/history` | Retrieve analysis history |
| DELETE | `/api/history/{id}` | Delete an analysis |
| GET | `/api/health` | Check server health |

### 10.1 Upload Image

**POST /api/upload**

Accepts an image file and initiates the visual analysis pipeline.

Request:

```text
multipart/form-data
image: uploaded_image.jpg
```

Expected response:

```json
{
  "success": true,
  "analysis_id": 1,
  "message": "Image analyzed successfully"
}
```

### 10.2 Retrieve Analysis

**GET /api/analysis/{id}**

Returns the complete analysis result.

### 10.3 Retrieve Causality

**GET /api/analysis/{id}/causality**

Returns cause-and-effect relationships.

### 10.4 Retrieve Event Sequence

**GET /api/analysis/{id}/sequence**

Returns the predicted event sequence.

### 10.5 Retrieve History

**GET /api/history**

Returns previously stored image analyses.

### 10.6 Delete Analysis

**DELETE /api/history/{id}**

Deletes an analysis and its associated records.

### 10.7 Health Check

**GET /api/health**

Checks whether the backend service is running.

Example:

```json
{
  "status": "healthy",
  "application": "SceneCause AI"
}
```

---

## 11. Frontend Application

The frontend is developed using React and Vite.

It provides an interactive interface for uploading images, viewing AI-generated results, and exploring causal relationships.

### 11.1 Home Page

The landing page introduces SceneCause AI.

Features:

- Project introduction.
- Hero section.
- Analyze Scene CTA.
- Feature overview.
- Technology highlights.
- Navigation menu.

### 11.2 Analyze Page

The image analysis page provides:

- Drag-and-drop image upload.
- File selection.
- Image preview.
- File validation.
- Analyze button.
- Loading indicators.
- Error messages.

### 11.3 Result Page

The result dashboard contains multiple visualization components.

**Scene Description**

Displays the AI-generated explanation.

**Event List**

Displays extracted events and their descriptions.

**Event Timeline**

Shows events in an ordered timeline.

**Causality Graph**

Displays relationships between cause and effect events.

**Interaction Cards**

Shows subjects, objects, and detected actions.

**Sequence View**

Displays predicted event progression.

### 11.4 History Page

Displays previously analyzed images.

Features:

- Analysis thumbnails.
- Scene descriptions.
- Analysis timestamps.
- View analysis action.
- Delete analysis action.

### 11.5 Responsive Design

The frontend is intended to support:

- Desktop screens.
- Laptops.
- Tablets.
- Mobile devices.

---

## 12. Installation and Setup

Follow these instructions to run the project locally.

### Prerequisites

Install the following:

- Python 3.11 or later.
- Node.js 20 or later.
- npm.
- Git.
- Visual Studio Code.
- Google Gemini API key.

### Step 1: Clone the Repository

```bash
git clone https://github.com/vishakha2121/scenecause-ai.git
```

Navigate into the project:

```bash
cd scenecause-ai
```

### Step 2: Backend Setup

Navigate to the backend:

```bash
cd backend
```

Create a Python virtual environment:

```bash
python -m venv venv
```

Activate it on Windows:

```cmd
venv\Scripts\activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

### Step 3: Configure Environment Variables

Create a `.env` file inside the backend directory.

Example:

```env
GEMINI_API_KEY=your_gemini_api_key_here
DATABASE_URL=sqlite:///./database/causality.db
APP_NAME=SceneCause AI
DEBUG=True
```

Replace the placeholder API key with your own Gemini API key.

Obtain API access through:

https://aistudio.google.com/apikey

Never commit your actual API key to GitHub.

### Step 4: Run the Backend

From the backend directory:

```bash
uvicorn main:app --reload
```

Backend URL:

```text
http://localhost:8000
```

Interactive API documentation:

```text
http://localhost:8000/docs
```

### Step 5: Frontend Setup

Open another terminal.

Navigate to the frontend:

```bash
cd frontend
```

Install dependencies:

```bash
npm install
```

Create a frontend `.env` file:

```env
VITE_API_BASE_URL=http://localhost:8000
```

Start the development server:

```bash
npm run dev
```

Frontend URL:

```text
http://localhost:5173
```

### Step 6: Access the Application

Open the frontend URL in your browser.

Upload an image, start the analysis, and explore the generated scene description, events, interactions, causal relationships, and predicted sequence.

---

## 13. Environment Configuration

### Backend Environment Variables

| Variable | Description |
|---|---|
| GEMINI_API_KEY | Google Gemini API key |
| DATABASE_URL | SQLite database connection |
| APP_NAME | Application name |
| DEBUG | Development debugging setting |

### Frontend Environment Variables

| Variable | Description |
|---|---|
| VITE_API_BASE_URL | Backend API base URL |

Environment files should remain private and must not be committed to the repository.

---

## 14. Testing

Testing helps verify the application's API functionality and reasoning components.

The project includes a test structure for:

- API endpoint validation.
- Image upload validation.
- Causality engine logic.
- Gemini service integration.
- Database operations.
- Response structure validation.

Run backend tests:

```bash
pytest
```

Run tests with detailed output:

```bash
pytest -v
```

Run frontend development checks:

```bash
npm run build
```

Gemini integration tests require a valid API key and internet connectivity.

---

## 15. Error Handling and Reliability

The application should handle common failure scenarios gracefully.

Examples include:

- Unsupported image formats.
- Missing image files.
- Corrupted image uploads.
- File size exceeding configured limits.
- Missing Gemini API key.
- Gemini API request failures.
- Invalid AI-generated JSON.
- Database connection errors.
- Missing analysis identifiers.
- Frontend network failures.

The backend should return meaningful HTTP status codes and structured error messages.

The AI response parser should validate generated data before saving it to the database.

For production deployment, uploaded files should be validated by their actual content rather than relying only on filename extensions or client-provided MIME types.

---

## 16. CPU-Friendly Architecture

SceneCause AI is designed to run without requiring a dedicated GPU.

Instead of downloading and executing large vision-language models locally, the application uses Google's Gemini API for image understanding and reasoning.

### Why This Architecture?

- No local GPU requirement.
- No large model downloads.
- Reduced local memory consumption.
- Faster initial setup.
- Access to multimodal AI capabilities.
- Suitable for ordinary development laptops.
- Easier integration with a Python backend.

The local machine handles:

- API requests.
- Image validation.
- Database operations.
- Frontend rendering.
- Response processing.
- Data visualization.

Heavy multimodal inference is handled through the cloud API.

**Note:** Internet connectivity and Gemini API availability are required for AI-powered analysis. API usage may be subject to rate limits, model availability, and pricing.

---

## 17. Security Considerations

Security is an important part of the application's architecture.

Recommended practices include:

1. Store API keys in environment variables.
2. Never expose Gemini API credentials in frontend code.
3. Validate uploaded image formats.
4. Configure maximum upload size.
5. Generate safe server-side filenames.
6. Prevent path traversal attacks.
7. Avoid executing uploaded files.
8. Configure CORS for trusted frontend origins.
9. Avoid exposing sensitive error details.
10. Keep uploaded files and database credentials outside public directories.
11. Apply API rate limits when deploying publicly.
12. Implement suitable file cleanup and deletion policies.

---

## 18. Limitations

SceneCause AI is a prototype for visual reasoning and portfolio development.

Its outputs have several limitations.

### Single-Image Temporal Limitations

A single image captures only one visual moment.

The system cannot reliably reconstruct the actual complete sequence of events from one image.

### Causal Inference Limitations

Visual correlation does not necessarily establish causation.

The AI generates plausible explanations based on visible evidence and contextual knowledge.

### Prediction Limitations

Predicted events are possibilities rather than guaranteed future outcomes.

### Model Dependency

The quality of results depends on the selected Gemini model, prompt design, image quality, and API availability.

### Confidence Calibration

AI-generated confidence scores are not automatically calibrated statistical probabilities.

These limitations should be considered when interpreting analysis results.

---

## 19. Future Enhancements

SceneCause AI can be extended into a more advanced visual intelligence platform.

### 19.1 Video-Based Causal Analysis

Extend the application to accept video files.

Potential capabilities:

- Frame extraction.
- Temporal event detection.
- Event transition tracking.
- Multi-frame scene understanding.
- Video event timelines.

### 19.2 Real-Time Scene Understanding

Integrate webcam or live video streams to analyze changing environments.

### 19.3 Advanced Knowledge Graphs

Represent entities, events, and causal relationships using graph-based data structures.

### 19.4 Multi-Image Comparison

Analyze multiple images to identify changes, transitions, and relationships between scenes.

### 19.5 Explainable AI

Provide evidence and explanations for inferred relationships.

Distinguish direct visual observations from model-generated hypotheses.

### 19.6 Confidence Evaluation

Introduce evaluation datasets and human annotations to measure:

- Event extraction accuracy.
- Interaction detection performance.
- Causal relationship quality.
- Sequence prediction accuracy.

### 19.7 Exportable Reports

Allow users to export analysis results in:

- PDF.
- JSON.
- CSV.

### 19.8 Advanced Visualization

Add more advanced interactive visualizations for event graphs and temporal relationships.

### 19.9 User Authentication

Introduce user accounts, individual analysis histories, and access control.

### 19.10 Cloud Deployment

Deploy the application using cloud infrastructure and managed database services.

---

## 20. Potential Real-World Applications

The underlying ideas behind SceneCause AI can be explored in several domains.

| Domain | Potential Application |
|---|---|
| Robotics | Understanding object interactions and scene context |
| Autonomous Systems | Interpreting environmental events |
| Smart Surveillance | Analyzing activity patterns |
| Sports Analytics | Understanding player actions and possible event progression |
| Industrial Monitoring | Identifying interactions between machines and objects |
| Education | Explaining visual situations and event relationships |
| Healthcare Research | Exploring visual activity understanding |
| Smart Environments | Interpreting interactions between people and objects |

These are potential extensions rather than validated capabilities of the current prototype.

---

## 21. Learning Outcomes

This project demonstrates practical experience in:

### Artificial Intelligence and Machine Learning

- Multimodal AI integration.
- Computer vision concepts.
- Prompt engineering.
- Structured AI outputs.
- Event extraction.
- Causal reasoning concepts.
- Sequence prediction.

### Backend Development

- Python application development.
- FastAPI architecture.
- REST API design.
- File upload processing.
- Request validation.
- Service-layer architecture.
- Exception handling.

### Frontend Development

- React application development.
- Component-based architecture.
- API integration.
- State management.
- Interactive dashboards.
- Data visualization.
- Responsive UI design.

### Database Engineering

- SQLite integration.
- Relational database design.
- SQL queries.
- Foreign key relationships.
- Persistent analysis storage.

### Software Engineering

- Modular project organization.
- Environment configuration.
- Git version control.
- API testing.
- Error handling.
- Full-stack integration.

---

## 22. GitHub Repository

**Repository Name:** SceneCause AI

**GitHub Repository:**  
https://github.com/vishakha2121/scenecause-ai

**Project Name:** Visual Scene Causality Engine

**Category:** Generative AI | Multimodal AI | Computer Vision | Full-Stack Development

---

## 23. Development Philosophy

SceneCause AI follows a modular development approach.

The application separates image processing, AI communication, event extraction, causal reasoning, sequence generation, API routing, database operations, and frontend visualization into independent components.

This architecture makes it easier to:

- Understand individual modules.
- Debug application behavior.
- Extend existing capabilities.
- Replace AI providers.
- Improve reasoning prompts.
- Add new visualization components.
- Introduce additional database entities.

The project prioritizes practical implementation, maintainability, modularity, and clear separation of responsibilities.

---

## 24. Conclusion

Visual Scene Causality Engine (SceneCause AI) explores how multimodal Generative AI can move beyond conventional image descriptions toward structured visual understanding.

By combining image analysis, event extraction, interaction detection, causal relationship inference, and event sequence prediction, the project demonstrates an approach to interpreting the meaning and possible progression of visual situations.

The integration of Gemini Vision, FastAPI, React, and SQLite creates a complete full-stack application that connects modern AI capabilities with practical software engineering.

The project also provides a foundation for future exploration of video understanding, temporal reasoning, explainable AI, and knowledge graph-based visual intelligence.

**SceneCause AI — From Visual Recognition to Causal Understanding.**

---

## 25. Author

**Developed by: Vishakha Katmore**

AI/ML Engineer | Generative AI Developer | Full-Stack Developer

**GitHub:** https://github.com/vishakha2121

**LinkedIn:** https://www.linkedin.com/in/vishakha-katmore-402780278/

---

<p align="center">

**SceneCause AI**

*See the Scene. Understand the Events. Discover the Connections.*

</p>

