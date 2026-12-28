# VisionCare: AI-Assisted Eye Disease Screening

A four-member team project for retinal screening. It has a patient mobile app, an admin website and a backend that runs the AI model.

> **Academic project, not for medical use.** Results are not a diagnosis.

## Parts

| Folder | What it is | Built with |
|---|---|---|
| `mobile` | Patient app: reports, appointments, notifications, eye-care guidance | Flutter, Dart, Firebase |
| `backend` | API, sign-in, reports and model inference | Python, FastAPI, PostgreSQL, PyTorch, timm, OpenCV |
| `admin-web` | Website for clinic staff | React, Vite |

## My contributions
- Developed Flutter application screens
- Supported backend work and database integration
- Helped with testing and documentation

## Running the project

**Backend**
```
cd backend
pip install -r requirements.txt
```
Copy `.env.example` to `.env`, fill in your own values, then run:
```
uvicorn app.main:app --port 8000
```

**Admin website**
```
cd admin-web
npm install
npm run dev
```

**Mobile app:** see [mobile/README.md](mobile/README.md).

## Not included
Datasets, trained model weights, patient data and Firebase keys are not in this repository. To run it, add your own Firebase configuration (see [mobile/FIREBASE_SETUP.md](mobile/FIREBASE_SETUP.md)) and model weights.

## Known limitation
The password reset flow needs verification (such as an emailed code) before any real-world use.
