# EchoLens

AI-powered surveillance system that detects critical events in video and turns them into readable incident reports, in real time.

Graduation project, B.S. Artificial Intelligence, Al Alamein International University, 2025.

Team: Ahmed Dawood, Amr Khaled, Mohamed Talat Elslmawy.

## What it does

EchoLens analyzes live streams or uploaded footage, detects events such as theft, fights, accidents and vandalism, and generates a descriptive report for each one. Detected incidents are pushed through an n8n workflow that sends Gmail alerts and logs the event metadata to Google Sheets.

## Stack

- YOLOv12 for object detection
- I3D for action recognition
- Gemini for narrative event summaries
- Flask for the web interface
- n8n for alerting and logging

## Structure

```
app.py                          Flask entry point
utils.py                        detection, recognition and summarisation helpers
grad.ipynb                      experiments and prototyping
templates/ static/              UI
workflow(alert+storing).json    n8n workflow
```

## Running it

```bash
git clone https://github.com/Elslmawy/EchoLens.git
cd EchoLens
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

Set your Gemini key as an environment variable before starting:

```bash
export GEMINI_API_KEY=your_key_here
```

Then:

```bash
flask run
```

The app runs at http://127.0.0.1:5000/

## n8n alerts

Import `workflow(alert+storing).json` into your n8n instance, activate it, and set `WEBHOOK_URL` in the templates to your n8n endpoint.

## Notes

- Model weights (`yolo12n.pt`) and the project presentation are not included here. Download the weights from the original repository.
- Never commit `.env`. Keys belong in environment variables.
