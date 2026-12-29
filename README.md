# 🎨 AI Comic Strip Generator

An AI-powered web application that transforms story ideas into creative four-panel comic strips. Enter a story prompt, choose a tone, and generate a comic with AI-written captions and AI-generated images.

## ✨ Features

- 📝 **Story Input:** Provide your own story idea.
- 🎭 **Multiple Tones:** Choose from Funny, Dramatic, Sad, Wholesome, and Sci-Fi.
- 🤖 **AI Story Generation:** Uses Groq to generate a four-panel comic script with captions and visual descriptions.
- 🖼️ **AI Image Generation:** Uses the Hugging Face Inference API with Stable Diffusion XL to generate panel images.
- 🎨 **Comic Display:** View the generated panels in a grid layout.
- 📄 **PDF Export:** Save the generated comic as a PDF.

## 🛠️ Technologies Used

**Backend**
- Python
- Flask
- Groq API
- Hugging Face Inference API
- Requests

**Frontend**
- HTML
- CSS
- JavaScript

**AI Models and Libraries**
- `openai/gpt-oss-20b` through Groq
- `stabilityai/stable-diffusion-xl-base-1.0` through Hugging Face
- jsPDF
- html2canvas

## 📂 Project Structure

```text
comicstrip/
├── app.py
├── requirements.txt
├── .gitignore
├── templates/
│   └── index.html
└── static/
    ├── css/
    │   └── style.css
    └── js/
        └── script.js
```

## ⚙️ Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/chaithranarendrabhandarkar2004/comicstrip.git
cd comicstrip
```

### 2. Create a virtual environment

```bash
python -m venv venv
```

Activate it:

**Windows**
```bash
venv\Scripts\activate
```

**macOS / Linux**
```bash
source venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

The requirements file should include Flask, Requests, python-dotenv, and Groq.

### 4. Configure API keys

Create a `.env` file in the project root:

```env
GROQ_KEY=your_groq_api_key
HUGGING_FACE_TOKEN=your_hugging_face_token
```

Obtain API credentials from:

- [Groq Console](https://console.groq.com/keys)
- [Hugging Face](https://huggingface.co/settings/tokens)

**Important:** Keep your `.env` file private. Never upload API keys to GitHub.

### 5. Run the application

```bash
python app.py
```

Open your browser and visit:

```text
http://127.0.0.1:5000
```

## 🚀 How It Works

1. Enter a story idea in the web interface.
2. Select a preferred story tone.
3. The Flask backend sends the prompt to Groq.
4. Groq generates four comic captions and corresponding visual descriptions.
5. The Hugging Face image-generation endpoint creates an image for each panel.
6. The frontend displays the completed comic strip.
7. Export the comic as a PDF.

## 🔮 Future Improvements

- Improve error handling and API response validation.
- Add more comic styles and customization options.
- Allow users to download individual panels.
- Improve PDF layout and export quality.
- Add options to regenerate individual panels.

## 👨‍💻 Author

**Chaithra Narendrabhandarkar**

[GitHub Profile](https://github.com/chaithranarendrabhandarkar2004)

---

⭐ If you find this project interesting, consider giving the repository a star!
