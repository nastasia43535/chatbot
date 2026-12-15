# Чат-бот поддержки

## Backend
cd backend
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
uvicorn main:app --reload
# Swagger: http://127.0.0.1:8000/docs

## Frontend
cd frontend
python -m http.server 5500
http://127.0.0.1:5500/

## Тесты
cd backend
pytest -v

## API
- POST /auth/register {email, password}
- POST /auth/login {email, password}
- POST /chat/session (Bearer)
- POST /chat/message {session_id, text} (Bearer)
- GET /chat/history/{session_id} (Bearer)