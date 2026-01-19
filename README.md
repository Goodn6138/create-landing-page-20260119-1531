# Landing Page Flask App

This repository contains a minimal Flask application that serves a simple landing page.

## Files

- **index.html** – The static HTML landing page with basic styling and a call‑to‑action button.
- **app.py** – Flask backend that serves `index.html` at the root (`/`).
- **requirements.txt** – Lists the Python dependencies (Flask).
- **README.md** – This documentation.

## Description

The goal is to **create a landing page**. The HTML includes a welcoming headline, a short description, and a "Get Started" button that points to `/signup` (you can implement the signup route later).

## Setup & Run

1. **Clone the repository**
   ```bash
   git clone <repo-url>
   cd <repo-directory>
   ```
2. **Create a virtual environment** (optional but recommended)
   ```bash
   python -m venv venv
   source venv/bin/activate   # On Windows use `venv\Scripts\activate`
   ```
3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```
4. **Start the Flask development server**
   ```bash
   python app.py
   ```
   The app will be available at `http://127.0.0.1:5000/`.

## Notes

- The Flask app runs in debug mode for easier development. For production, disable debug and consider using a proper WSGI server.
- The landing page is intentionally simple but you can extend the styling or add more routes as needed.

---

Enjoy building your landing page!