# DoctorApp: AI-Powered Healthcare Assistant

**DoctorApp** is a comprehensive Android application designed to bridge the gap between patients and healthcare professionals.  
The app provides a seamless platform for finding doctors and includes a sophisticated, AI-powered chatbot to answer health-related queries, offering preliminary guidance and information.

---

## 🩺 Key Features

- **Doctor Discovery:** Easily search and browse a list of doctors, view detailed profiles including specialty, experience, qualifications, and clinic information.  
- **AI Health Assistant:** An intelligent chatbot powered by the **Google Gemini API**, that provides informative answers to general health questions and symptom-based queries in real-time.  
- **Specialized AI Responses:** The chatbot acts as a medical assistant, providing helpful suggestions while always encouraging users to consult with a qualified professional.  
- **Safety First:** Every AI-generated response includes a disclaimer to ensure users understand that the chatbot is *not* a substitute for a real doctor.  
- **Modern Architecture:** Built using modern Android development practices, including a clean **MVVM architecture** for the chat feature, ensuring a scalable and maintainable codebase.

---

## ⚙️ Technology Stack

This project is built with a mix of modern and traditional Android technologies to deliver a robust user experience.

### 🖥️ UI
- **Jetpack Compose:** For the modern, declarative UI of the chatbot screen.  
- **XML Layouts & Fragments:** For traditional parts like doctor lists and profiles.

### 🔧 Core
- **Kotlin:** The official language for modern Android development.  
- **Coroutines:** For managing asynchronous operations smoothly, especially for API calls.

### 🌐 Networking
- **Retrofit:** A type-safe HTTP client for communicating with the Google Gemini API.  
- **OkHttp & Gson:** For efficient network requests and JSON parsing.

### 🧩 Architecture
- **MVVM (Model-View-ViewModel):** The chat feature is separated into `ChatViewModel` and `ChatRepository` for better testability and modularity.

### 🤖 AI
- **Google Gemini API:** Integrated to provide intelligent and context-aware chat responses.

---

## 🚀 Setup

To build and run this project yourself, you’ll need an API key from **Google AI Studio**.

1. Create a file named `local.properties` in the root directory of the project.  
2. Add your API key to the file like this:
   ```properties
   GEMINI_API_KEY="YOUR_API_KEY_HERE"
