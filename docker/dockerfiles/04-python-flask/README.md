# Python Flask container

This template expects `app.py` and `requirements.txt` in the build context. The Flask development server must bind to `0.0.0.0` inside the container to be reachable through the published port. The source handout used Python 3.6; this repository uses a newer Python example because Python 3.6 is obsolete. Check dependency compatibility before building.

```bash
docker build -t flask-app:dev -f docker/dockerfiles/04-python-flask/Dockerfile .
docker run --rm -p 5000:5000 flask-app:dev
```
