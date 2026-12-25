# AI Resume Assistant

Upload a resume (PDF) and ask questions about it. Answers are generated only from the resume content.

## Tech Stack
Python, FastAPI, Streamlit, ChromaDB, PyPDF2, Google Gemini

## How It Works
1. Text is extracted from the PDF and split into chunks.
2. Each chunk is converted into an embedding and stored in ChromaDB.
3. A question is embedded and matched against the stored chunks.
4. Gemini answers using the matched chunks as context.

## API
- `POST /upload`: upload a resume PDF
- `POST /search`: ask a question

## Setup
```
cd backend
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
```
Create `backend/.env`:
```
GEMINI_API_KEY=your_key_here
```

## Run
Terminal 1 (in `backend`, venv active):
```
uvicorn main:app --reload
```
Terminal 2 (in `backend`, venv active):
```
streamlit run streamlit_app.py
```