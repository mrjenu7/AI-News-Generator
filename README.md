# 📰 AI News Generator using CrewAI + OpenRouter

An AI-powered News & Blog Generator built with Streamlit, CrewAI, OpenRouter, and Serper Search API.

This application researches any topic from the internet and automatically generates a professional blog article using multi-agent AI collaboration.

---

# 🚀 Features

- 🌐 Web Research using Serper API
- 🤖 Multi-Agent AI Workflow with CrewAI
- ✍️ AI Blog Writing System
- 📰 Generates Professional Markdown Articles
- 🎛️ Adjustable Temperature Settings
- 🔥 Multiple OpenRouter Model Support
- 📥 Download Generated Articles
- ⚡ Streamlit Web Interface

---

# 🛠️ Tech Stack

- Python
- Streamlit
- CrewAI
- OpenRouter API
- LiteLLM
- Serper API
- dotenv

---

# 📂 Project Structure

```bash
AI-News-Generator/
│
├── app.py
├── .env
├── requirements.txt
└── README.md
```

---

# ⚙️ Installation

## 1. Clone Repository

```bash
git clone https://github.com/yourusername/AI-News-Generator.git

cd AI-News-Generator
```

---

## 2. Create Virtual Environment

### Windows

```bash
python -m venv venv

venv\Scripts\activate
```

### Linux / Mac

```bash
python3 -m venv venv

source venv/bin/activate
```

---

## 3. Install Dependencies

```bash
pip install -r requirements.txt
```

---

# 🔑 Environment Variables

Create a `.env` file in the project root.

```env
OPENROUTER_API_KEY=your_openrouter_api_key
SERPER_API_KEY=your_serper_api_key
```

---

# ▶️ Run Application

```bash
streamlit run app.py
```

---

---

# 🧠 How It Works

The project uses two AI agents:

## 1. Senior Research Analyst
- Searches the web
- Collects latest information
- Verifies facts and sources
- Creates structured research reports

## 2. Content Writer
- Converts research into readable blogs
- Creates headings and sections
- Maintains citations and references
- Produces polished markdown articles

---

# 📸 Application Workflow

1. Enter a topic
2. Select AI model
3. Adjust creativity level
4. Click Generate Content
5. AI researches and writes article
6. Download generated markdown file


---

# 🎯 Future Improvements

- Add image generation
- Add PDF export
- Add SEO optimization
- Add multilingual article generation
- Add article summarization
- Deploy on Streamlit Cloud

---


---

# 👨‍💻 Author

Developed by Jenish Patel 🚀