# Set-up (Locally):
Set up guide to run the web-page locally on your computer.

## Requirements:
* Node.js 18.0.0+ and npm 9.0.0+
* Python 3.9+
* API key from Groq, Google Gemini, or OpenAI
* RAM: Minimum 8GB (16GB recommended)
* Disk: 5GB free space
* Network: Stable internet connection (for API calls)
* Cloned and naviagted to repo on local machine

## Cloning:
```bash
git clone https://github.com/ahmadi-ux/Depression-detector.git
cd Depression-detector
```

## Frontend:
Navigate to frontend:
```bash
cd vite-project
```
Install frontend dependencies:
```bash
npm install

# Verify frontend setup
npm run lint
```
Start the frontend at http://localhost:5173:
```bash
npm run dev
```

## Backend
Navigate to backend:
```bash
cd ../backend
```
Create environment:
```bash
python -m venv .venv

.venv\Scripts\activate # Windows (Command Prompt)
.\.venv\Scripts\Activate.ps1 # Windows (Powershell)
source .venv/bin/activate # Mac or Linux
```
Install dependencies:
```bash
cd ../../ # Go to Depression-detector
pip install -r requirements.txt

# Create environment file for API keys
cd backend/Common
# Create .env file with:
# GROQ_API_KEY=your_key_here
# GOOGLE_API_KEY=your_key_here
# OPENAI_API_KEY=your_key_here

# Test backend import
cd ../../ # Go to Depression-detector
python -c "from backend.unified_engine import run_llm_job; print('✓ Backend loaded')"
```
Start the backend, server runs on http://localhost:5000:
```bash
cd api
python app.py
```

# How-to-use: