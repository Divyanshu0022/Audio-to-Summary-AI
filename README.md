# Audio-to-Summary AI 🎙️➡️📝
![Untitled video - Made with Clipchamp (2)](https://github.com/user-attachments/assets/19c04e7e-cf71-4308-85a7-cd56f5f66b2e)


An AI-powered application that transforms spoken content from audio files into concise, structured text summaries. This tool leverages a powerful combination of **Google's Gemini 1.5 Flash** for accurate audio transcription and **Meta's Llama 3.1** (via Hugging Face Transformers) for intelligent summarization.

The entire application is wrapped in a user-friendly **Gradio web interface**, allowing users to simply upload or record audio and receive a clean summary in seconds.

<img width="1993" height="263" alt="Gemini_Generated_Image_hpm1f5hpm1f5hpm1" src="https://github.com/user-attachments/assets/1021277a-3e45-4c2c-b7ff-280234bd8840" />


## 🚀 Why Is This Important?

In today's fast-paced environment, valuable information is often locked away in audio recordings of meetings, lectures, webinars, and interviews. Manually transcribing and summarizing this content is tedious and time-consuming.

**Audio-to-Summary AI** solves this problem by creating an automated pipeline that not only extracts the information but also repurposes it into a digestible, shareable format. This allows teams to:

- **Maximize Content Value**: Instantly turn a one-hour meeting into a structured summary for stakeholders.
- **Save Time and Resources**: Automate the work of transcriptionists and note-takers.
- **Improve Accessibility**: Quickly create written summaries of spoken content for wider distribution.

---

## 🔄 Workflow

### 1️⃣ Audio Transcription (Speech-to-Text)
- User uploads an audio file (`.mp3`, `.wav`, etc.) via the Gradio interface.
- The audio is sent to **Google Gemini 1.5 Flash** via API.
- Gemini returns a clean, accurate, and verbatim transcript.

### 2️⃣ Summary Generation (Text-to-Text)
- The transcript is passed to a **Hugging Face-hosted Meta Llama 3.1 (8B Instruct)** model.
- A custom prompt instructs Llama to act as a summarization assistant and reformat the transcript into a structured summary.
- The final summary is displayed in Markdown format via Gradio.

---

## ✨ Key Features

- **🎛️ Easy-to-Use Interface**: Simple audio upload and one-click generation powered by Gradio.
- **🎯 High-Accuracy Transcription**: Uses Google's Gemini 1.5 Flash for reliable speech-to-text.
- **🧠 Intelligent Summarization**: Llama 3.1 generates clear, structured summaries from transcripts.
- **⚡ Fast API Integration**: Gemini accessed via official SDK for seamless transcription.
- **📄 Markdown Output**: Summaries are returned in clean, readable Markdown format.

---

## 🧰 Tech Stack

### AI Models
- **Transcription**: Google Gemini 1.5 Flash (via API)  
- **Generation**: `meta-llama/Meta-Llama-3.1-8B-Instruct` via Hugging Face Transformers

### Frameworks & Libraries
- `Gradio`: Web interface
- `Hugging Face Transformers`: Model loading and inference
- `google-generativeai`: Gemini API SDK

---

## ⚙️ Setup and Usage

This project is designed to run in a GPU-enabled environment like **Google Colab**.

` The credit goes to ED donner for his zero doubt teaching and explaining.`
