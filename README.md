# 🎓 LectureLens AI – AI-Powered Lecture Summarization and Study Material Generation

An AI-powered educational application that converts lecture materials into easy-to-understand summaries, structured study notes, important concepts, and quiz questions using Natural Language Processing and Large Language Models.

## 📌 Project Overview

Students often spend considerable time reviewing lengthy lecture materials and video lectures to prepare for examinations. Extracting important information and creating study notes manually can be time-consuming.

**LectureLens AI** aims to simplify this process by using AI to transform lecture content into organized and useful study materials.

The application accepts two types of input:

- **PDF Documents** – Upload lecture PDFs and extract their text content.
- **YouTube Videos** – Enter a YouTube video URL and process its available lecture transcript.

The extracted content is processed using the **Groq API and a configured Large Language Model (LLM)** to generate summaries, structured notes, important concepts, and quiz questions.

The application provides an interactive Streamlit interface where students can generate, view, practice, and export their study materials.

## 🎯 Objectives

- Develop an AI-powered lecture processing application.
- Extract useful information from PDF documents and YouTube lectures.
- Generate concise lecture summaries.
- Create structured and understandable study notes.
- Identify important concepts and keywords.
- Generate quiz questions to support self-assessment.
- Provide an easy-to-use interface for students.
- Allow users to export generated study materials.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| Streamlit | Interactive web application interface |
| Groq API | Access to Large Language Model capabilities |
| LLM | Text understanding and study material generation |
| PDF Processing Library | Extract text from PDF documents |
| YouTube Processing Library | Retrieve available YouTube transcript content |
| Python-dotenv | Environment variable management, if used |
| Other Dependencies | Supporting application functionality |

*Note: Verify the exact package names and versions against `requirements.txt` before publishing this table.*

## 🧠 NLP and AI Functionality

The project uses Large Language Model capabilities to process lecture content and generate educational materials.

| NLP Task | Description |
|---|---|
| Text Extraction | Extract lecture content from supported input sources |
| Text Summarization | Generate concise summaries of lecture content |
| Note Generation | Convert lecture content into structured study notes |
| Keyword Extraction | Identify important concepts and keywords |
| Question Generation | Generate quiz questions based on lecture content |
| Answer Generation | Generate answers for quiz questions |
| Text Understanding | Use the configured LLM to interpret lecture content |

## ⚙️ System Architecture

The application follows a content-processing and AI-generation workflow.

```text
              ┌─────────────────────┐
              │        User         │
              └──────────┬──────────┘
                         │
              ┌──────────▼──────────┐
              │ Streamlit Interface │
              └──────────┬──────────┘
                         │
                ┌────────▼────────┐
                │  Input Selection │
                └────────┬────────┘
                         │
             ┌───────────┴───────────┐
             │                       │
      ┌──────▼──────┐        ┌───────▼──────┐
      │ PDF Upload  │        │ YouTube URL  │
      └──────┬──────┘        └───────┬──────┘
             │                       │
      ┌──────▼──────┐        ┌───────▼──────┐
      │ PDF Text    │        │ Transcript   │
      │ Extraction  │        │ Retrieval    │
      └──────┬──────┘        └───────┬──────┘
             │                       │
             └───────────┬───────────┘
                         │
                ┌────────▼────────┐
                │  Text Processing │
                └────────┬────────┘
                         │
                ┌────────▼────────┐
                │    Groq API     │
                │   Configured    │
                │      LLM        │
                └────────┬────────┘
                         │
             ┌───────────┼───────────┐
             │           │           │
       ┌─────▼────┐ ┌────▼─────┐ ┌───▼─────┐
       │ Summary  │ │  Notes   │ │  Quiz   │
       └─────┬────┘ └────┬─────┘ └───┬─────┘
             │           │           │
             └───────────┼───────────┘
                         │
                ┌────────▼────────┐
                │ Display Results │
                └────────┬────────┘
                         │
                ┌────────▼────────┐
                │ PDF / TXT Export│
                └─────────────────┘
```

## 📂 Project Structure

The following is the expected documentation layout. Replace it with the exact structure found in the repository before publishing.

```text
LectureLens-AI/
│
├── app.py
│
├── modules/
│   ├── pdf_processor.py
│   ├── youtube_processor.py
│   └── ai_generator.py
│
├── assets/
│
├── outputs/
│
├── requirements.txt
├── .env.example
├── .gitignore
└── README.md
```

**Important:** The file and folder names above are illustrative. Use the actual repository structure and explain each existing module accurately.

## 🚀 Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/rokith-dev/LectureLens-AI.git
```

### 2. Navigate to the Project

```bash
cd LectureLens-AI
```

### 3. Create a Virtual Environment

```bash
python -m venv .venv
```

### 4. Activate the Environment

Windows:

```bash
.venv\Scripts\activate
```

### 5. Install Dependencies

```bash
pip install -r requirements.txt
```

### 6. Configure Environment Variables

Create a `.env` file in the project root and configure the required Groq credentials.

```env
GROQ_API_KEY=your_groq_api_key
GROQ_MODEL=your_configured_model_id
```

Use the actual variable names and model configuration expected by the application. Never upload your real API key to GitHub.

### 7. Run the Application

```bash
python -m streamlit run app.py
```

Open the local Streamlit URL displayed in the terminal.

## 🖥️ Application Features

- PDF lecture document upload and processing.
- YouTube lecture URL processing.
- Automatic lecture content extraction.
- AI-powered lecture summarization.
- Structured study note generation.
- Important concepts and keyword identification.
- Quiz question and answer generation.
- Interactive quiz functionality.
- Export study materials as PDF.
- Export study materials as TXT.
- User-friendly Streamlit dashboard.

## 🔄 Application Workflow

1. Open the LectureLens AI application.
2. Select the PDF or YouTube input option.
3. Upload a lecture PDF or enter a YouTube video URL.
4. Extract the lecture content.
5. Process the extracted text using the configured Groq LLM.
6. Generate lecture summaries and structured notes.
7. Identify important concepts and keywords.
8. Generate quiz questions and answers.
9. Attempt the available quiz.
10. Export the generated study materials in supported formats.

## 📊 Output and Results

LectureLens AI transforms lecture content into multiple study resources.

| Input | Generated Output |
|---|---|
| PDF Lecture | Summary, notes, keywords, and quiz |
| YouTube Lecture URL | Summary, notes, keywords, and quiz |
| Generated Study Content | PDF and TXT exports |

The application provides an interactive interface for viewing generated materials and practising with quiz questions.

*Note: Formal model evaluation metrics have not been included because verified evaluation results are not available.*

## 🔮 Future Enhancements

- Support for additional document formats such as DOCX and PPTX.
- Multilingual lecture summarization.
- Improved quiz customization.
- Difficulty-based question generation.
- Flashcard generation.
- Lecture topic classification.
- Student progress tracking.
- User authentication and saved study history.
- Improved handling of long lecture content.

## ⚠️ Limitations

- Generated content depends on the quality of the input lecture material.
- YouTube processing depends on transcript availability and access.
- AI-generated summaries and answers may require manual verification.
- API usage depends on Groq service availability and configured usage limits.
- Very long lecture materials may require additional text-processing or chunking.

## 👨‍💻 Project Information

**Project Title:** LectureLens AI – An AI-Powered Lecture Summarization and Study Material Generation System

**Domain:** Artificial Intelligence and Natural Language Processing

**Programming Language:** Python

**AI Integration:** Groq API with a configured Large Language Model

**Application Framework:** Streamlit

**Application Type:** AI-Powered Educational Application

**GitHub Repository:** [rokith-dev/LectureLens-AI](https://github.com/rokith-dev/LectureLens-AI)

**GitHub Profile:** [rokith-dev](https://github.com/rokith-dev)

---

⭐ If you find this project useful, consider giving the repository a star.
