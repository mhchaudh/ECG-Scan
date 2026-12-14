# ECG Scan

Our seven-person team built ECG Scan with the University of Alberta's Department of Medicine to convert photos of paper ECGs into digital waveforms.

[Converter](backend/ECGenius/utils/image_converter/ecg_processing.py) &nbsp; · &nbsp; [System design](docs/softwareDesign.md) &nbsp; · &nbsp; [Tests](frontend/tests)

![ECG Scan capture screen beside an illustration of three synthetic ECG traces](readme-assets/workflow.webp)

**Use synthetic ECGs for testing.** The app digitizes waveforms, but the [diagnosis labels](backend/ECGenius/utils/ecg_processor.py) and [highlighted regions](backend/ECGenius/api/image_routes.py) are random examples for the interface. They have no clinical meaning.

## From paper to waveform

1. **Capture.** Take a picture or drop in an image, crop it and confirm the scan. The React app keeps scan history in IndexedDB so you can compare scans in the same browser.
2. **Locate the leads.** The Flask API passes the image to YOLOv7. The converter crops the detected regions and removes markers before tracing each lead.
3. **Export.** OpenCV and NumPy turn the traces into sample values. The converter saves a NumPy array and writes a [WFDB](https://wfdb.readthedocs.io/) record with a header and signal file for the 12-lead layout.

I built the capture and history views, connected them to the Flask API and wrote Selenium tests for [uploading a scan](frontend/tests/UploadPictureAndCropTest.js) and [comparing scans](frontend/tests/Comparing.js). I also coordinated the team's sprints as Scrum Master.

## Run locally

Use Python 3.10, Node.js and npm. The Flask app uses SQLite. On a fresh checkout, install the detector dependencies first so the backend's PyTorch versions take precedence.

```sh
cd backend
python3.10 -m venv .venv
source .venv/bin/activate
detector=ECGenius/utils/image_converter/yolov7
python -m pip install -r "$detector/requirements.txt"
python -m pip install -r requirements.txt
flask --app run.py db init
flask --app run.py db migrate -m "Initial migration"
flask --app run.py db upgrade
python run.py
```

For later runs, activate the environment and start `python run.py` from `backend/`. On Windows, use `.venv\Scripts\activate.bat` in Command Prompt.

In another terminal, start the frontend from the repository root.

```sh
cd frontend
npm install
export VITE_API_URL=http://127.0.0.1:5000
npm run dev
```

Open the local URL Vite prints. If you change the Flask port, update `VITE_API_URL` to match.
