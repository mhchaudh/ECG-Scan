# ECG Scan

Digitizing paper ECGs into waveform data.

**University of Alberta · Department of Medicine · Capstone project**

`React` `Flask` `Python` `YOLOv7` `OpenCV` `WFDB`

## The workflow

```text
Camera / image upload
        |
        v
Image confirmation and cropping
        |
        v
Flask API -> region detection -> waveform extraction
        |
        v
WFDB signal records -> scan history / comparison
```

The application supports image capture and drag-and-drop uploads, scan history backed by IndexedDB, and ECG comparison. The Python pipeline extracts 12-lead waveform data from ECG images.

<img src="docs/images/softwareArchitecture.png" alt="Project software architecture diagram" width="850">

## My contributions

I worked on React capture and upload components, integration with the Flask computer vision pipeline, and Selenium end-to-end tests. As Scrum Master, I coordinated sprints for our seven-person team.

## Stack

| Area | Tools |
| --- | --- |
| Frontend | React, JavaScript, Vite, Material UI, IndexedDB |
| Backend | Flask, SQLAlchemy, Flask-Migrate |
| Signal processing | YOLOv7, OpenCV, NumPy, PyTorch, WFDB |
| Testing | Selenium, Jest |

## Local development

Use Python 3.10 for compatibility with the image conversion dependencies.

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

On Windows, activate with `venv\Scripts\activate`. Run migration initialization only for a fresh migration directory.

In a separate terminal:

```bash
cd frontend
npm install
npm run dev
```

Open the URL printed by Vite. For the standalone image conversion pipeline, see its [setup notes](backend/ECGenius/utils/image_converter/README.md).

## Documentation

[Project requirements](docs/projectRequirements.md) · [Software design](docs/softwareDesign.md) · [UI design](docs/UX-UI-design.md)

This is an academic prototype, not a validated clinical diagnostic device.
