# Interview Questions

## Backend setup

Create `backend/.env` with this placeholder:

```env
GEMINI_API_KEY=your_key_here
```

Replace `your_key_here` with your own Gemini API key. From the project root, start the backend:

```powershell
cd backend
python -m uvicorn main:app --reload
```

With the server running, open the frontend at [http://127.0.0.1:8000](http://127.0.0.1:8000).
