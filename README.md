# Artinerary

<p align="center">
  <img src="docs/img/cover.jpg" alt="Artinerary cover" width="560">
</p>

Artinerary is a Django web app for exploring NYC public art. Browse artworks on an interactive map, search by location or artist, save favorites, build itineraries and events around nearby art, and leave comments.

## Architecture

<p align="center">
  <img src="docs/img/architecture.png" alt="Artinerary architecture" width="820">
</p>

The Django app serves the map, itineraries, events and chatbot. Sign-in goes through Google, data lives in Postgres (SQLite locally), media files in S3, and the chatbot uses Gemini.

## Run locally

```bash
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```

## Tests

```bash
python manage.py test
coverage run manage.py test && coverage report
```

See `tests/README.md` for details.
