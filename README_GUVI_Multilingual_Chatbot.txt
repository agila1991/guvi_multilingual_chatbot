# GUVI Multilingual GPT Chatbot

## Overview
The **GUVI Multilingual GPT Chatbot** is an AI-powered conversational assistant designed to interact with users in multiple languages.  
It automatically detects the user's input language, translates it to English, generates intelligent responses using GPT, and translates the output back to the user’s native language.  

This project is built using **Streamlit** for the frontend, integrated with **translation APIs** and **GPT-based models** for natural conversation.

---

## Features
- 🌍 **Multilingual Support** – Supports English, Hindi, Tamil, Telugu, and more.
- 🤖 **AI-Powered Responses** – Uses GPT to generate contextual and relevant replies.
- 🔄 **Automatic Language Detection & Translation** – No manual language selection required.
- 🎨 **Streamlit UI** – Simple, interactive, and user-friendly web interface.
- ☁️ **Deployable** – Can be deployed on Hugging Face Spaces, AWS, or Streamlit Cloud.

---

## Tech Stack
- **Frontend**: Streamlit
- **Backend**: Python
- **AI Engine**: GPT-based models
- **Libraries/Tools**: 
  - `transformers` (for language models)
  - `googletrans` or `deep-translator` (for translations)
  - `langdetect` (for language detection)
  - `streamlit` (for UI)

---

## Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/your-username/guvi-multilingual-chatbot.git
   cd guvi-multilingual-chatbot
   ```

2. Create a virtual environment and activate it:
   ```bash
   python -m venv venv
   source venv/bin/activate   # For Linux/Mac
   venv\Scripts\activate    # For Windows
   ```

3. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

4. Run the Streamlit app:
   ```bash
   streamlit run app.py
   ```

---

## Usage
1. Enter your message in any supported language (e.g., Hindi, Tamil, Telugu, English).
2. The chatbot detects the language, processes your input, and generates a response.
3. The response is translated back to your input language and displayed.

---

## Project Structure
```
guvi_multilingual_chatbot/
│── app.py                # Main Streamlit application
│── requirements.txt      # Python dependencies
│── README.md             # Project documentation
│── utils/
│   ├── translator.py     # Translation and language detection logic
│   ├── gpt_engine.py     # GPT response generation logic
│── assets/               # Images, icons, etc.
```

---

## Deployment
The chatbot can be deployed on:
- **Hugging Face Spaces**
- **Streamlit Cloud**
- **AWS / Azure / GCP**

---

## Future Enhancements
- 🎙️ Voice input and output (speech-to-text & text-to-speech integration).
- 📚 Domain-specific fine-tuned models for GUVI-related queries.
- 📊 Analytics dashboard to track user queries and chatbot performance.

---

## License
This project is licensed under the MIT License.

---

## Author
Developed as part of the **GUVI AI Projects** initiative.  
For queries, reach out at: [https://www.guvi.in](https://www.guvi.in)
