# Samadhi Receipt Generator (Streamlit)

## Run locally
```bash
python -m venv .venv
source .venv/bin/activate   # mac/linux
pip install -r requirements.txt
streamlit run app.py
```

## Settings you can edit (no code changes)
Edit `settings.json` to change:
- AUTHORIZED_OFFICERS
- PURPOSE_OPTIONS
- PAYMENT_METHODS
- MEMBERSHIP_TIERS

## Secrets (do NOT commit)
Put these into `.streamlit/secrets.toml` for local testing:
- APPS_SCRIPT_URL
- APPS_SCRIPT_TOKEN

For Streamlit Community Cloud, add the same values in the app's **Secrets** section.
