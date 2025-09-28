# Sharpbot

## Run locally
```bash
pip install -r requirements.txt
uvicorn app:app --reload --host 0.0.0.0 --port 8000
```

## Deploy on Render
This project includes a `render.yaml` file.

1. Push this repo to GitHub.
2. Connect it to Render.
3. It will auto-detect build & start commands.

## GitHub Actions Deployment
This repo includes `.github/workflows/deploy.yml`.  
Add the following GitHub secrets:

- `RENDER_API_KEY`
- `RENDER_SERVICE_ID`
