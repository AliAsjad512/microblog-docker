# Microblog — Dockerized 🐳

This is Miguel Grinberg's Flask Microblog application, which I dockerized as a learning project to deepen my Docker skills.

## My Journey

I came into this project with some basic Docker knowledge, but I had never dockerized a real Python web application from scratch. Starting with just a `requirements.txt` and a Flask app, I worked through the entire process of writing a production-ready Dockerfile.

It wasn't smooth sailing — I hit several real-world errors along the way:

### Errors I Fixed Along the Way

- **`flask: not found`** — learned the difference between build time and runtime, and why migrations belong in a startup script, not in the Dockerfile
- **`[[: not found`** — discovered that `sh` and `bash` are not the same thing, and Alpine Linux changes the rules
- **`useradd: not found`** — learned that Alpine Linux uses `adduser` instead of the standard `useradd`
- **Container exiting immediately** — understood how overriding `CMD` with `/bin/sh` in detached mode causes instant exit

## What I Built

- A fully working Dockerized Flask application using `boot.sh` for runtime startup
- Non-root user setup for container security
- Multistage build to dramatically reduce image size

## Optimization Results

| Version | Approach | Size |
|---|---|---|
| `pyapp:v1` | Standard `python:3.11` | 1.78GB |
| `pyapp:v2` | Multistage + Alpine | **268MB** |

**85% reduction in image size** by switching to a multistage build with `python:3.11-alpine`.

## Key Concepts Learned

- Reading `requirements.txt` to determine system dependencies
- Layer caching strategy — copy requirements before app code
- Build time vs runtime separation
- Non-root user for security
- `sh` vs `bash` vs Alpine's `ash`
- Multistage builds — only copying what's needed to run
- Alpine Linux vs full Debian images

## Tech Stack

- Python 3.11 (Alpine)
- Flask
- Gunicorn
- PostgreSQL (psycopg2-binary)
- Docker multistage build

## How to Build

```bash
docker build -t microblog:latest .
```

## How to Run

```bash
docker run -d -p 5000:5000 --name microblog microblog:latest
```

## Original Project

This application was originally built by Miguel Grinberg as part of his [Flask Mega-Tutorial](https://blog.miguelgrinberg.com/post/the-flask-mega-tutorial-part-i-hello-world).

