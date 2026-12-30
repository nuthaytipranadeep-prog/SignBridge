# SignBridge

SignBridge is a web app for learning sign language with a webcam. It tracks hand landmarks in real time, compares them with recorded sign samples, and gives learners lessons, practice, a timed quiz, a translator, and a progress dashboard.

## Screenshots

| Home | Learn |
| --- | --- |
| ![SignBridge home page](docs/screenshots/home.png) | ![Learn signs page](docs/screenshots/learn.png) |

| Practice | Dashboard |
| --- | --- |
| ![Practice page](docs/screenshots/practice.png) | ![Progress dashboard](docs/screenshots/dashboard.png) |

## Features

- **Learn** — browse alphabet and number signs with descriptions of each hand shape.
- **Practice** — show a sign to the webcam and get live recognition feedback.
- **Timed quiz** — answer up to 10 signs, with 15 seconds for each sign and bonus points for time remaining.
- **Translator** — convert recognised signs shown to the camera into text.
- **Progress dashboard** — view quiz results and practice progress.
- **Admin recording** — an admin can record additional webcam samples for each sign to improve recognition.
- **Accounts** — users register and sign in; passwords are stored as hashes, not plain text.

## How recognition works

1. Google MediaPipe Hand Landmarker finds 21 landmark points on the user's hand in the browser.
2. The landmark coordinates are normalised so recognition is less sensitive to hand position and size.
3. The normalised points are compared with the recorded samples for each sign.
4. The closest match below the recognition threshold is shown as the recognised sign.
5. Results are smoothed over several frames to reduce flickering between signs.

The repository includes seed data for 36 signs (A–Z and 1–10) and their recorded landmark samples, so a fresh clone can practise and take the quiz without first recording every sign.

## Tech stack

- **Backend:** Python, Flask
- **Database:** SQLite
- **Frontend:** HTML, CSS, JavaScript, Jinja templates
- **Hand tracking:** Google MediaPipe Hand Landmarker (loaded in the browser)
- **Charts:** Chart.js

## Run locally

You need Python 3 and a webcam. Camera access works on `localhost` in modern browsers.

```bash
git clone https://github.com/nuthaytipranadeep-prog/SignBridge.git
cd SignBridge
python -m venv venv
```

Activate the virtual environment:

```powershell
# Windows PowerShell
venv\Scripts\Activate.ps1
```

```bash
# macOS / Linux
source venv/bin/activate
```

Install dependencies and start the app:

```bash
pip install -r requirements.txt
python app.py
```

Then open <http://127.0.0.1:5000>, register an account, and allow camera access when the browser asks.

The first registered account becomes the admin account, which can record extra sign samples. Later accounts are student accounts.

## Project structure

```text
SignBridge/
├── app.py                  # Flask routes, authentication, database setup
├── data/
│   └── seed_signs.json     # Sign descriptions and recorded landmark samples
├── static/
│   ├── hand.js             # MediaPipe hand-tracking setup
│   └── style.css
├── templates/              # Jinja pages: learn, practice, quiz, translator, dashboard
└── requirements.txt
```

The local SQLite database (`signbridge.db`) is created on first run and is intentionally not committed, because it contains user accounts and progress.

## Roadmap

- Add a short demo video.
- Support more signs beyond the alphabet and numbers, including common words.
- Improve recognition accuracy with more samples from different users and lighting conditions.
- Deploy a public demo so recruiters can try it without cloning the repository.

## Author

**Pranadeep Nuthayti** — BTech CSE (AI), Marwadi University.

## License

© 2026 Pranadeep Nuthayti. All rights reserved. This code is shared for viewing and portfolio purposes; it may not be copied, redistributed, or used commercially without permission.
