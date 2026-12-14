# ECG Scan

A web application for converting paper ECG images into digital 12-lead waveform records. Built as a capstone with the University of Alberta's Department of Medicine.

<img src="https://raw.githubusercontent.com/mhchaudh/Portfolio-2/main/public/ECGScan.png" alt="ECG Scan application preview" width="100%">

## How it works

Users photograph or upload an ECG, confirm the image and send it to a Flask API. A Python pipeline detects regions using YOLOv7, extracts waveform data with OpenCV and produces WFDB signal records. The frontend supports scan history and comparisons.

I worked on the React capture and upload components, backend integration and Selenium tests, and served as Scrum Master for our seven-person team.

<details>
<summary>Software architecture</summary>

<img src="docs/images/softwareArchitecture.png" alt="Original project architecture diagram" width="100%">

</details>

**Stack:** React, Vite, Flask, SQLAlchemy, Python, YOLOv7, OpenCV, NumPy, PyTorch, WFDB, Selenium.

## Development

Python 3.10 is recommended for the image conversion dependencies.

```bash
cd backend
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
flask --app run.py db init
flask --app run.py db migrate -m "Initial migration"
flask --app run.py db upgrade
python3 run.py
```

Initialize migrations only if the migration directory does not exist. On Windows, activate the environment using `venv\Scripts\activate`.

In a separate terminal:

```bash
cd frontend
npm install
npm run dev
```

Open the URL printed by Vite.

## Project documentation

[Requirements](docs/projectRequirements.md) · [Software design](docs/softwareDesign.md) · [UI design](docs/UX-UI-design.md) · [Image conversion setup](backend/ECGenius/utils/image_converter/README.md)

Academic prototype; not a validated clinical diagnostic device.
