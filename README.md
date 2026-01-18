# Unified Aadhaar Insight Portal (UIDAI Hackathon 2026)

A comprehensive data analytics platform designed to unlock societal trends from Aadhaar enrolment and update datasets.

## Features
- **Migration Tracker**: Visualizes state-to-state movement patterns.
- **Anomaly Detection**: Identifies potential fraud or system glitches.
- **Inclusion Index**: Highlights under-served regions.
- **Real-time Data Stream**: Simulated Kafka stream using WebSockets.
- **Authentication**: Simple Login/Register system with SQLite database.

## Project Structure
- `backend/`: FastAPI application (Python) + SQLite Database.
- `frontend/`: Vanilla HTML/CSS/JS application.

## How to Run

### 1. Backend Setup
The backend handles the API and the real-time WebSocket stream.

Open a terminal and run:
```bash
cd backend
# Install dependencies (if not already installed)
pip install -r requirements.txt

# Run the server
uvicorn app.main:app --port 8000 --reload
```
The backend will run at `http://localhost:8000`.

### 2. Frontend Setup
The frontend is a static website. You can serve it using Python's built-in HTTP server.

Open a **new** terminal and run:
```bash
cd frontend
python -m http.server 8080
```
The frontend will be available at `http://localhost:8080`.

## Usage
1. Open `http://localhost:8080/register.html` to create an account.
2. Login at `http://localhost:8080/login.html`.
3. You will be redirected to the **Dashboard**.
4. Explore the **Migration Tracker**, **Anomalies**, and other pages via the sidebar.
