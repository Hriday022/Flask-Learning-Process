# Flask Learning Process

A Flask web application — "a website made just for the love of the game."

## Project Structure

```
app.py            # Main Flask application entry point
requirements.txt  # Python dependencies
replit.md         # This file
```

## Tech Stack

- **Language:** Python 3.11
- **Framework:** Flask
- **Production Server:** Gunicorn
- **Port:** 5000

## Running the App

**Development:**
```
python app.py
```
Runs Flask dev server with debug mode on `0.0.0.0:5000`.

**Production:**
```
gunicorn --bind=0.0.0.0:5000 --reuse-port app:app
```

## Deployment

Configured for autoscale deployment using Gunicorn.
