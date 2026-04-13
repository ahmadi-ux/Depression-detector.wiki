# Welcome to the Depression-detector wiki!

All of the sections/links are either spreadsheets, docs, or files on google drive. 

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

## Frontend:
Navigate to backend:
```bash
cd vite-project
```
```bash
# Install frontend dependencies
npm install

# Verify frontend setup
npm run lint
```
Start the frontend at http://localhost:5173
```bash
npm run dev
```

## Backend
Navigate to backend:
```bash
cd backend
```
Install dependencies and create environment
```bash
pip install -r requirements.txt

# Create environment file for API keys
cd backend/Common
# Create .env file with:
# GROQ_API_KEY=your_key_here
# GOOGLE_API_KEY=your_key_here
# OPENAI_API_KEY=your_key_here

# Test backend import
python -c "from backend.unified_engine import run_llm_job; print('✓ Backend loaded')"
```
Navigate to api and start the backend at port 5000
```bash
cd api
python app.py
# Server runs on http://localhost:5000
```

# How-to-use: