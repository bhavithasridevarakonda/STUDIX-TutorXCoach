# Studix

**An AI-Powered Personal Learning, Examination, and Career Development Platform**

## About :

Studix is an AI-powered learning platform designed to support students throughout their academic and career journeys. It combines intelligent exam preparation, personalized career guidance, learning progress tracking, and contextual AI memory in one platform. 

The goal is to create a continuous learning experience where students can manage their academic goals, strengthen technical skills, and prepare for future career opportunities.

## Key Features

### 1. AI Exam Tutor
- Provides explanations for academic concepts and difficult topics.
- Generates short, 2-mark, 5-mark, and 10-mark answers.
- Helps with programming examples and step-by-step problem-solving.
- Generates important questions, MCQs, and mock assessments.
- Supports learning through uploaded notes, documents, and study materials.

### 2. AI Career Coach
- Provides personalized career guidance and learning roadmaps.
- Helps students improve programming and technical skills.
- Supports coding practice, DSA preparation, and interview preparation.
- Recommends learning activities based on career goals and current skill levels.

### 3. Persistent AI Memory
- Maintains relevant student information and learning context.
- Connects academic and career-related conversations.
- Uses previous learning interactions to provide more contextual responses.
- Supports personalized recommendations across sessions.

### 4. Document Intelligence
- Supports academic document uploads.
- Extracts and processes document content.
- Uses Retrieval-Augmented Generation (RAG) to provide context-aware responses.
- Retrieves relevant information from uploaded study materials.

### 5. Student Dashboard
- Displays academic and career development summaries.
- Provides quick access to Tutor and Coach.
- Shows recent activities, learning tasks, and progress.
- Presents personalized learning recommendations.

### 6. Progress Analytics and Learning History
- Tracks completed learning activities and tasks.
- Monitors skill development and study progress.
- Identifies weak areas and revision requirements.
- Provides learning summaries and weekly progress reports.

## Working

**AI Tutor Workflow**
- Students select subjects or upload academic materials.
- The system identifies relevant learning content.
- Students interact with the AI Tutor to understand concepts, solve problems, and prepare for examinations.
- Learning activities and progress can be recorded for future reference.

**AI Coach Workflow**
- Students define career goals and technical skills.
- The system helps organize personalized learning roadmaps.
- Students work on recommended tasks, coding practice, and interview preparation.
- Progress information supports future recommendations.

**Shared AI Memory**
- Relevant student information and learning context are maintained.
- Previous interactions help provide continuity between sessions.
- Tutor and Coach can use relevant shared context while keeping academic and career activities organized.

## Main Application Navigation

- **Home:** Personalized dashboard with learning summaries, recent activity, and quick access to features.
- **Tutor:** Academic assistance, subject management, document-based learning, and examination preparation.
- **Coach:** Career guidance, skill development, coding practice, and interview preparation.
- **My Progress:** Learning history, task completion, skill progress, and performance analytics.
- **Profile:** Student information, preferences, and account settings.

## System Architecture

Studix follows a modular architecture that separates the user interface, AI services, student information, and learning records.

```text
                    STUDIX
                       |
               Student Dashboard
                       |
             ---------------------
             |                   |
          AI Tutor            AI Coach
             |                   |
      Academic Learning     Career Development
             |                   |
      Document Intelligence  Learning Roadmaps
             |                   |
             ---------------------
                       |
                Shared AI Memory
                       |
                Context Retrieval
                       |
                 AI Service Layer
                       |
                Gemini Integration
                       |
                 Backend Services
                       |
              Database and Storage
                       |
               Progress Analytics
```

## Technology Stack

- **Mobile Application:** Flutter and Dart.
- **Web Application:** Responsive Web Architecture.
- **Backend:** Supabase.
- **Database:** PostgreSQL.
- **Vector Database:** pgvector.
- **Authentication:** Supabase Authentication.
- **Cloud Storage:** Supabase Storage.
- **Server-side Functions:** Supabase Edge Functions.
- **AI Integration:** Google Gemini API.
- **AI Architecture:** Retrieval-Augmented Generation (RAG).
- **Semantic Search:** Embeddings and Vector Search.
- **Version Control:** Git and GitHub.
- **Cloud Development:** GitHub Codespaces.
- **CI/CD:** GitHub Actions.

## Application Platforms

Studix is designed to support both mobile and web experiences.

- **Mobile:** Flutter-based interface with touch-friendly navigation and layouts.
- **Web:** Responsive interface with expanded dashboards, learning views, and analytics.

Both platforms are intended to share the same backend services, student profile, AI capabilities, and learning records.

## Security and Privacy

The intended architecture includes:

- Secure user authentication.
- Row Level Security (RLS) for user-specific data.
- Private document storage.
- Secure handling of AI API keys.
- Input validation and access control.
- User control over personal learning information and memory.

## Development Environment

The development workflow focuses on cloud-based tools to support efficient development.

- GitHub for version control and project collaboration.
- GitHub Codespaces for cloud development.
- Supabase for backend and database services.
- GitHub Actions for automated workflows.

## Development Roadmap

1. Establish the design system and application structure.
2. Develop the dashboard and navigation.
3. Build the Tutor and Coach interfaces.
4. Set up authentication and database architecture.
5. Integrate AI chat functionality.
6. Implement document processing and RAG.
7. Develop persistent AI memory.
8. Add career roadmaps and task management.
9. Build progress analytics and learning history.
10. Perform testing, security checks, and deployment.

## Developer

**Bhavitha Sri**
