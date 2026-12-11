# Linux Python Flask project: Secure Door Access Control with the FaceOnLive SDK

Grant building and room access with on-premise face recognition and anti-spoofing.

Use this template to explore secure door access control with the FaceOnLive SDK on Linux (Python Flask).

## Use case notes

Access decisions depend on an enrolment list. Keep that list on the on-premise server and make the allow or deny call there, not in the browser or on the door panel.

## Why this starter

- Turnstile and door controller integration
- 1:N identification against an enrolled staff list
- Fully on-premise, no cloud dependency
- Built on the [FaceOnLive SDK](https://github.com/FaceOnLive/Face-Recognition-SDK-Linux), written in Python
- Includes a browser capture page in `frontend/` and a backend in Python

## Prerequisites

- Python 3
- Linux with a browser for the capture page
- The FaceOnLive Linux SDK package

## Setup

1. Download the SDK files from [Face-Recognition-SDK-Linux releases](https://github.com/FaceOnLive/Face-Recognition-SDK-Linux/releases).
2. Request a license key from [FaceOnLive](https://solutions.faceonlive.si) and keep it out of source control.
3. Add the SDK following the integration guide in [Face-Recognition-SDK-Linux](https://github.com/FaceOnLive/Face-Recognition-SDK-Linux).
4. Start the on-premise SDK service on port 8092, activate it with your license, then start this backend and open `frontend/index.html` in a browser.

Tip: In production, put the Flask app behind a reverse proxy and terminate TLS there.

## Files

```
linux-flask-door-access/
├── README.md
├── .gitignore
├── app.py
├── requirements.txt
├── frontend/index.html
├── frontend/styles.css
└── frontend/app.js
```

## Handling data safely

- Never commit license keys, secrets or customer images.
- Test liveness and matching with consented test data only.

## Related SDKs

- [Face Recognition SDK](https://solutions.faceonlive.si)
- [Face Liveness Detection SDK](https://solutions.faceonlive.si)
- [ID Card and Passport Recognition SDK](https://solutions.faceonlive.si)

Thanks for looking. The backend layer is intentionally small so you can swap in your own service code.
