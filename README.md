# 🧠 Cogni: Adaptive Cognitive Training and Research-Grounded AI Assistance

> **Train your cognitive skills. Track your progress. Understand the science behind it.**

Cogni is a Flutter-based cognitive training and research assistance application that combines interactive brain-training games, machine-learning-based adaptive difficulty, cognitive performance analytics, and a research-grounded AI assistant.

The application provides an interactive environment where users can practice different cognitive skills, monitor their performance over time, and explore educational explanations supported by scientific literature.

---

## 📸 App Preview

<!-- Add your actual application screenshots inside docs/screenshots/ -->

| Home Screen | Games Library |
|:---:|:---:|
| ![Home Screen](screenshots/Home.png) | ![Games Library](screenshots/Games.png) |

| Cognitive Training | Progress Dashboard |
|:---:|:---:|
| ![Game Screen](screenshots/ColorStroopGame.png) | ![Progress Screen](screenshots/ProgressDashboard.png) |

### 🎥 Application Demo

**Watch Cogni in action:** [View Application Demo](https://drive.google.com/file/d/1cnGSkaKhtUby71lRFrjw3aao0M4VBDgX/view?usp=sharing)

<!-- Replace the link above with your uploaded GitHub video or demo URL. -->

---

## ✨ Key Features

- **Five Cognitive Training Games:** Interactive activities designed around attention, memory, processing speed, inhibition, and logical reasoning.
- **Adaptive Difficulty:** Machine learning and psychometric rules help adjust game difficulty based on user performance.
- **Cognitive Performance Analytics:** Tracks accuracy, reaction time, scores, session history, and performance trends.
- **Research-Grounded AI Assistant:** A Retrieval-Augmented Generation (RAG) system that answers educational questions using retrieved scientific research.
- **Personalized Progress Tracking:** Displays performance history, unlocked levels, and individual game statistics.
- **User Accounts & Guest Mode:** Supports registration, login, and guest access.
- **Offline-Friendly Storage:** Stores user preferences and session information locally.
- **Accessible Interface:** Light and dark themes, colourblind-friendly game symbols, and sound and haptic controls.

---

## 🎮 Cognitive Training Modules

Cogni currently includes five interactive cognitive training games.

### 1. Colour Stroop
**Cognitive Domain:** Selective Attention and Response Inhibition

A Stroop-based activity where users identify the ink colour of a displayed word rather than simply reading the word. It introduces congruent and incongruent trials to explore interference and response inhibition.

### 2. Memory Matrix
**Cognitive Domain:** Visual and Working Memory

Challenges users to observe and remember visual patterns and reproduce them accurately.

### 3. Speed Tap
**Cognitive Domain:** Processing Speed and Motor Inhibition

Measures how quickly users respond to target stimuli while avoiding distractors. Reaction time and response accuracy contribute to performance evaluation.

### 4. Focus Radar
**Cognitive Domain:** Attention and Target Detection

Provides an interactive activity focused on identifying relevant visual stimuli while maintaining attention.

### 5. Logic Flow
**Cognitive Domain:** Logical Reasoning and Pattern Recognition

Challenges users to identify relationships, patterns, and logical structures through interactive tasks.

---

## 🤖 Research-Grounded AI Assistant

Cogni integrates an AI-powered research assistant using **Retrieval-Augmented Generation (RAG)**.

Instead of relying entirely on the language model's internal knowledge, the system retrieves relevant scientific literature and uses that context to generate educational explanations.

### How RAG Works

1. **Research Collection:** Scientific research abstracts are collected and organized into a knowledge corpus.
2. **Text Embeddings:** Sentence Transformers convert research content into numerical vector representations.
3. **Vector Storage:** ChromaDB stores the embeddings and associated research metadata.
4. **Semantic Retrieval:** When a user asks a question, relevant research documents are retrieved based on semantic similarity.
5. **AI Response Generation:** Google Gemini uses the retrieved context to generate an understandable answer.
6. **Source Attribution:** Relevant research sources are displayed alongside the generated response.

### AI Technology Stack

| Component | Technology |
|---|---|
| Language Model | Google Gemini |
| Embedding Model | Sentence Transformers |
| Vector Database | ChromaDB |
| Retrieval Pipeline | Python-based RAG |
| Research Sources | PubMed research abstracts |
| Backend API | FastAPI |

**Example questions:**
- What is the Stroop effect?
- How does working memory function?
- Why does reaction time change during cognitive tasks?
- What is response inhibition?
- How does attention affect cognitive performance?

The assistant is designed for educational and research exploration. It is not a medical diagnostic tool.

---

## 🧪 Machine Learning & Cognitive Analytics

Cogni incorporates machine-learning models to support adaptive difficulty and performance analysis.

### Adaptive Difficulty Engine

The backend includes a trained Stacking Ensemble model that combines multiple machine-learning algorithms:

- Support Vector Machine (RBF)
- Random Forest
- Gradient Boosting
- Multi-Layer Perceptron (MLP)
- Logistic Regression as the final estimator

The model evaluates performance-related features and predicts one of three difficulty adjustments:

- **Level Up (+1):** Increase difficulty.
- **Level Held (0):** Maintain the current difficulty.
- **Level Down (-1):** Reduce difficulty.

A psychometric rule-based fallback is also implemented if the trained model is unavailable.

### Cognitive Performance Metrics

The backend evaluates:

- Response accuracy
- Response time
- Difficulty level
- Baseline response time
- Cognitive performance score
- Recommended next difficulty

### Non-Linear Performance Analytics

Cogni also implements analytical methods to examine performance patterns over multiple sessions:

- Exponential reaction-time decay analysis.
- Quadratic learning-curve fitting.
- Speed-accuracy relationship analysis.
- Session-based performance trends.

The machine-learning training workflow uses a generated psychometric dataset for model development and benchmarking. These models are experimental components of the application and should not be interpreted as clinically validated cognitive assessments.

---

## 🛠️ Technology Stack

### Frontend

| Technology | Purpose |
|---|---|
| Flutter | Cross-platform application development |
| Dart | Application programming language |
| Provider | State management |
| Google Fonts (Inter) | Typography |
| fl_chart | Performance visualizations |
| shared_preferences | Local data storage |
| HTTP | Backend API communication |

### Backend

| Technology | Purpose |
|---|---|
| Python | Backend and ML development |
| FastAPI | REST API development |
| SQLite | Cognitive session storage |
| ChromaDB | Vector database |
| Sentence Transformers | Text embeddings |
| Google Gemini | AI response generation |
| Scikit-learn | Machine learning |
| Joblib | Trained model persistence |

### Supported Platforms

- Android
- iOS
- Windows Desktop
- Web (Google Chrome / Microsoft Edge)

---

## 🏗️ System Architecture

```text
                 COGNI APPLICATION
                         |
              Flutter Frontend (Dart)
                         |
       +-----------------+-----------------+
       |                 |                 |
   User System      Training Games    AI Assistant
       |                 |                 |
   Provider         Game Providers     RAG Service
       |                 |                 |
   Local Storage    Session Metrics    FastAPI Backend
       |                 |                 |
       +-----------------+-----------------+
                         |
                   Python Backend
                         |
          +--------------+--------------+
          |              |              |
      Adaptive ML    Analytics       RAG Pipeline
          |              |              |
      Stacking       Performance     Sentence
      Ensemble       Analysis        Transformers
          |              |              |
          |           SQLite         ChromaDB
          |                             |
          |                       Research Corpus
          |                             |
          |                       Google Gemini
          +--------------+--------------+
                         |
                  Results & Insights
```

---

## 📁 Project Structure

```text
cogni_app/
│
├── android/                 # Android platform files
├── ios/                     # iOS platform files
├── windows/                 # Windows desktop files
├── linux/                   # Linux platform files
├── macos/                   # macOS platform files
├── web/                     # Web platform files
│
├── assets/
│   └── rag_lite_corpus.json # Research knowledge corpus
│
├── lib/
│   ├── models/              # Application data models
│   ├── providers/           # State management
│   ├── screens/             # Application screens
│   ├── services/            # Storage, analytics and RAG services
│   ├── theme/               # Application themes and colours
│   └── widgets/             # Reusable UI components
│
├── backend/
│   ├── database/            # Database operations
│   ├── ml/                  # ML models and analytics
│   │   └── artifacts/       # Trained models and benchmarks
│   ├── rag/                 # RAG pipeline and retrieval
│   ├── tests/               # Backend tests
│   └── main.py              # FastAPI application
│
├── test/                    # Flutter tests
├── pubspec.yaml             # Flutter dependencies
└── README.md
```

---

## 🚀 Installation & Setup

### Prerequisites

Install the following tools before running Cogni:

- Flutter SDK (compatible with the Dart SDK constraint in `pubspec.yaml`)
- Dart SDK
- Python 3.12
- Git
- Visual Studio Code
- Google Chrome (for web execution)

### 1. Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
cd cogni_app
```

### 2. Install Flutter Dependencies

```bash
flutter pub get
```

### 3. Run the Flutter Application

**For Google Chrome:**

```bash
flutter run -d chrome
```

**For Windows Desktop:**

```bash
flutter run -d windows
```

---

## 🧠 Backend Setup

The AI assistant and backend-powered cognitive analytics require the Python backend.

### 1. Create a Virtual Environment

From the project root:

```powershell
py -3.12 -m venv backend/rag_venv
```

### 2. Activate the Environment

```powershell
.\backend\rag_venv\Scripts\Activate.ps1
```

### 3. Install Dependencies

```powershell
python -m pip install -r backend/rag/requirements.txt
```

### 4. Generate the Vector Database

```powershell
python backend/rag/ingest.py
```

This prepares the local ChromaDB vector store from the included research dataset.

### 5. Configure the Gemini API Key

Create a file named `.env` inside the `backend` folder.

Add:

```env
GEMINI_API_KEY=your_gemini_api_key
```

Get your API key from [Google AI Studio](https://aistudio.google.com/).

**Important:** Never upload your `.env` file or expose your API key on GitHub.

### 6. Start the Backend Server

```powershell
cd backend
python -m uvicorn main:app --port 8001
```

The backend will be available at:

- API: http://127.0.0.1:8001
- API Documentation: http://127.0.0.1:8001/docs
- Health Check: http://127.0.0.1:8001/health

Keep the backend terminal running while using backend-dependent features.

---

## 🔗 Backend API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/` | Backend status |
| GET | `/health` | Backend health and RAG readiness |
| POST | `/evaluate-game` | Evaluate cognitive game performance |
| GET | `/cognitive-history` | Retrieve cognitive session history |
| POST | `/analytics/non-linear-curves` | Analyze performance curves |
| GET | `/analytics/model-metrics` | Retrieve model benchmark results |
| POST | `/rag/query` | Ask the research assistant a question |

Interactive API documentation is available through FastAPI Swagger UI at `/docs`.

---

## 📊 Testing & Code Quality

Run the Flutter test suite:

```bash
flutter test
```

Run Flutter static analysis:

```bash
flutter analyze
```

---

## 🔒 Privacy, Safety & Disclaimer

- Cogni is designed as an educational cognitive training and self-tracking application.
- It is not a medical device and does not diagnose, treat, or prevent any medical condition.
- Machine-learning outputs are experimental performance estimates, not clinical assessments.
- The AI assistant provides educational explanations based on retrieved research and may still produce inaccurate information.
- Users should not enter confidential personal or medical information into the AI assistant.
- API keys and private credentials must remain outside the public repository.

---

## 🔮 Future Scope

Potential future improvements include:

- Expanding the library of cognitive training games.
- Improving adaptive learning and personalization.
- Enhancing longitudinal cognitive performance analytics.
- Expanding the research knowledge base.
- Improving cross-device synchronization.
- Adding more comprehensive accessibility features.
- Conducting further model evaluation using appropriate validated datasets.

---

## 👥 Contributors

Developed collaboratively as a project exploring cognitive training, machine learning, analytics, and research-grounded AI assistance.

---

## 📄 License

A license has not yet been specified. Please add an appropriate license before permitting reuse or redistribution.

---

<p align="center">
  **Cogni — Train. Track. Understand.**
</p>

