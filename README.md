<h1 align="center"><img src="readme-assets/title.svg" alt="ECG Scan" width="100%"></h1>

<p align="center">
  <a href="#features">Features</a> &nbsp;·&nbsp;
  <a href="#processing-pipeline">Pipeline</a> &nbsp;·&nbsp;
  <a href="#setup">Setup</a> &nbsp;·&nbsp;
  <a href="#tests">Tests</a>
</p>

<p align="center">
  <code>Python</code> <code>JavaScript</code> <code>React</code> <code>Flask</code> <code>OpenCV</code> <code>NumPy</code> <code>YOLOv7</code> <code>WFDB</code> <code>IndexedDB</code> <code>Selenium</code>
</p>

**ECG Scan** converts a photo of a paper ECG into digital waveforms for all 12 leads. The web app also keeps a local scan history and lets users compare two recordings lead by lead.

Our team of seven built the prototype for the University of Alberta's Department of Medicine as a [capstone project](docs/projectRequirements.md).

> **Clinical limits**
>
> Use synthetic images for testing. The prototype generates [diagnosis labels](backend/ECGenius/utils/ecg_processor.py) and [highlighted regions](backend/ECGenius/api/image_routes.py) randomly to demonstrate the interface. They have no clinical meaning.

## <img src="readme-assets/section-01.svg" width="42" alt="" align="absmiddle">Features

| Stage | Behaviour |
| --- | --- |
| **Capture** | Take a photo or drag in an image, crop it and confirm the area to process. |
| **Digitization** | Locate individual leads, trace the waveforms and save the signals as a NumPy array and a WFDB record. |
| **Review** | Filter scan history by date, identifier or status. Select two records to compare individual leads. |
| **Feedback** | Record feedback on sample results and explore the map view by simulated diagnosis. |

## <img src="readme-assets/section-02.svg" width="42" alt="" align="absmiddle">Processing pipeline

1. **Upload.** The [React client](frontend/src/Pages/ConfirmUpload.jsx) sends the confirmed image to `POST /api/image`. IndexedDB stores the scan history in the current browser.
2. **Lead detection.** The [Flask route](backend/ECGenius/api/image_routes.py) prepares the image. YOLOv7 detects lead regions, and the [converter](backend/ECGenius/utils/image_converter/ecg_processing.py) crops them and removes markers.
3. **Signal extraction.** [OpenCV and NumPy](backend/ECGenius/utils/image_converter/image_to_sequence.py) extract the signal samples. The converter aligns the array lengths and writes `Q0001_raw.npy`, `Q0001.hea` and `Q0001.dat` on the server.

The Flask API also uses SQLite for structured records. Removing a scan from browser history only clears the local entries.

## <img src="readme-assets/section-03.svg" width="42" alt="" align="absmiddle">Setup

Use **Python 3.10**, **Node.js** and **npm**. Start both terminals at the repository root.

### Flask API

For a fresh checkout, create a virtual environment in `backend/`. Install the detector requirements first so the backend's PyTorch versions take precedence.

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

On later runs, activate the virtual environment and start `python run.py` from `backend/`.

### React client

In the second terminal, set `VITE_API_URL` to the Flask address without the `/api` suffix.

```sh
cd frontend
npm install
VITE_API_URL=http://127.0.0.1:5000 npm run dev
```

Open the URL printed by Vite.

<details>
<summary><strong>Windows setup</strong> · Command Prompt</summary>

Use `py -3.10 -m venv .venv` and `.venv\Scripts\activate.bat` in `backend`. In `frontend`, run `set VITE_API_URL=http://127.0.0.1:5000` before `npm run dev`.

</details>

## <img src="readme-assets/section-04.svg" width="42" alt="" align="absmiddle">Tests

- **Backend** — In `backend/`, activate the environment and run `python -m pip install pytest` followed by `python -m pytest tests`. The suite covers [API routes](backend/tests/test_api.py) and [signal extraction](backend/tests/test_ecg.py).
- **Frontend** — In `frontend/`, run `npm test` for Jest and `npm run lint` for ESLint.
- **Browser** — The [Selenium scripts](frontend/tests) expect Chrome and the app at `http://localhost:5173`. With both servers running, use `node tests/Comparing.js` from `frontend/` for the comparison workflow.
