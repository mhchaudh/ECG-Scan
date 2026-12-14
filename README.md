<h1 align="center"><img src="readme-assets/title.svg" alt="ECG Scan" width="100%"></h1>

<p align="center">
  <a href="docs/softwareDesign.md">Design</a> &nbsp;·&nbsp;
  <a href="#features">Features</a> &nbsp;·&nbsp;
  <a href="#setup">Setup</a> &nbsp;·&nbsp;
  <a href="#tests">Tests</a>
</p>

**ECG Scan** is a web application for digitizing paper ECGs. It converts a photo or uploaded image into waveform data for a 12-lead ECG and provides a browser workspace for reviewing and comparing scans.

We built this prototype as a seven-person capstone project for the University of Alberta's Department of Medicine.

> **Clinical limits**
>
> Use synthetic images for testing. The prototype generates [diagnosis labels](backend/ECGenius/utils/ecg_processor.py) and [highlighted regions](backend/ECGenius/api/image_routes.py) randomly to demonstrate the interface. They have no clinical meaning.

## Features

| Stage | Behaviour |
| --- | --- |
| Capture | Take a photo or drag in an image, crop it and confirm the area to process. |
| Digitization | Locate individual leads, trace the waveforms and save the signals as a NumPy array and a WFDB record. |
| Review | Filter scan history by date, identifier or status. Select two records to compare individual leads. |
| Feedback | Record feedback on sample results and explore the map view by simulated diagnosis. |

<details>
<summary><strong>Interface preview</strong> · Capture screen and synthetic ECG traces</summary>

![The capture interface next to an illustration of three synthetic leads](readme-assets/workflow.webp)

[Interface design](docs/UX-UI-design.md) · [Sequence diagram](docs/images/sequenceDiagram.png) · [Project requirements](docs/projectRequirements.md)

</details>

## Processing pipeline

1. The [React client](frontend/src/Pages/ConfirmUpload.jsx) sends the confirmed image to `POST /api/image`. IndexedDB stores the scan history in the current browser.
2. The [Flask route](backend/ECGenius/api/image_routes.py) prepares the image. YOLOv7 detects lead regions, and the [converter](backend/ECGenius/utils/image_converter/ecg_processing.py) crops them and removes markers.
3. [OpenCV and NumPy](backend/ECGenius/utils/image_converter/image_to_sequence.py) extract the signal samples. The converter aligns the array lengths and writes `Q0001_raw.npy`, `Q0001.hea` and `Q0001.dat` on the server.

The Flask API also uses SQLite for structured records. Removing a scan from browser history only clears the local entries.

### My contribution

I built the camera, upload and history views in React, connected them to the processing API and wrote Selenium tests for the capture and comparison workflows. I also coordinated sprints as Scrum Master.

## Setup

Use Python 3.10, Node.js and npm. Run the backend commands from a fresh checkout. Install the detector requirements first so the backend's PyTorch versions take precedence.

```sh
cd backend
python3.10 -m venv .venv
source .venv/bin/activate
python -m pip install -r ECGenius/utils/image_converter/yolov7/requirements.txt
python -m pip install -r requirements.txt
```

Initialize the local database once, then start Flask.

```sh
flask --app run.py db init
flask --app run.py db migrate -m "Initial migration"
flask --app run.py db upgrade
python run.py
```

In a second terminal, start at the repository root. Set `VITE_API_URL` to the Flask address without the `/api` suffix.

```sh
cd frontend
npm install
VITE_API_URL=http://127.0.0.1:5000 npm run dev
```

Open the URL printed by Vite. On later runs, activate the virtual environment and start `python run.py` from `backend/`.

<details>
<summary><strong>Windows setup</strong> · Command Prompt</summary>

Use `py -3.10 -m venv .venv` and `.venv\Scripts\activate.bat` in `backend`. In `frontend`, run `set VITE_API_URL=http://127.0.0.1:5000` before `npm run dev`.

</details>

## Tests

- **Backend** — In `backend/`, activate the environment and run `python -m pip install pytest` followed by `python -m pytest tests`. The suite covers [API routes](backend/tests/test_api.py) and [signal extraction](backend/tests/test_ecg.py).
- **Frontend** — In `frontend/`, run `npm test` for Jest and `npm run lint` for ESLint.
- **Browser** — The [Selenium scripts](frontend/tests) expect Chrome and the app at `http://localhost:5173`. With both servers running, use `node tests/Comparing.js` from `frontend/` for the comparison workflow.
