
A minimal Flask web app with a basic login form. It checks a hardcoded username and password and returns a success or error message accordingly.
- Python 3.x
- Flask (micro web framework)

![Login Page Screenshot](screenshot.png) <!-- Optional: add a screenshot if you like -->

Make sure Python 3 and `pip` are installed on your system.

1. **Clone the repository:**
   ```bash
   git clone https://github.com/your-username/flask-login-app.git
   cd flask-login-app
python -m venv venv
source venv/bin/activate  # On Windows use: venv\Scripts\activate
pip install flask
python app.py
flask-login-app/

├── app.py
├── README.md
└── requirements.txt  # (optional)
if user == "admin" and pwd == "12345":

To make the project more portable, include a `requirements.txt` file:

```txt
Flask
pip freeze > requirements.txt
