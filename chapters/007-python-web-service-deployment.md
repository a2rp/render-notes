# Chapter 007: Python Web Service Deployment

This chapter deploys a small FastAPI application as a Render Web Service. The same deployment ideas apply to Flask, Django, and other Python frameworks, but their application entry points and server commands differ.

## Learning goals

- prepare Python dependencies for a reproducible deploy;
- identify the ASGI/WSGI application object;
- use a production server command and Render's port;
- pin a Python version intentionally;
- diagnose common Python build and startup failures.

## 1. Minimal FastAPI project

```text
fastapi-demo/
  main.py
  requirements.txt
  .python-version
```

`main.py`:

```python
from fastapi import FastAPI

app = FastAPI()

@app.get("/")
def home():
    return {"message": "Hello from Render"}

@app.get("/health")
def health():
    return {"status": "ok"}
```

`requirements.txt`:

```text
fastapi
uvicorn[standard]
```

For real projects, pin dependencies or use a lockfile/managed dependency tool so local and hosted installs are predictable.

## 2. Build and start commands

For a simple FastAPI app with `main.py` containing `app = FastAPI()`, Render's basic documented setup is:

```text
Build Command: pip install -r requirements.txt
Start Command: uvicorn main:app --host 0.0.0.0 --port $PORT
```

The `main:app` notation means “import the `app` object from `main.py`.” If your file is `src/api.py` and the FastAPI object is `application`, the module reference must reflect that layout, for example `src.api:application` when the package is importable.

The server must bind to `0.0.0.0` and the platform port. In local development you can provide a fallback port, but the production command should use the environment setting.

## 3. WSGI and ASGI

Python web frameworks expose an application interface to a server:

- **WSGI** is common for synchronous frameworks such as Flask and Django deployments.
- **ASGI** supports asynchronous request handling and is used by FastAPI and modern async apps.

Use a server compatible with the app interface. A WSGI application needs a WSGI-compatible server; an ASGI app needs an ASGI server such as Uvicorn. The import target must point to the framework application object.

## 4. Set a Python version

Render may use a default Python version that differs by service creation date. To avoid an unexpected runtime change, configure the version using the currently supported mechanism, such as `PYTHON_VERSION` or a `.python-version` file. Check Render's current Python version documentation for required format and precedence.

Example `.python-version`:

```text
3.13.5
```

Choose a version supported by every dependency. A locally successful project can fail if a package requires a newer Python version than the deployed runtime.

## 5. Django and Flask adaptations

The steps are similar, but the entry point differs:

- **Flask:** identify the module and Flask app object. Use a production WSGI server command appropriate for the project rather than `flask run` for production.
- **Django:** commit `manage.py`, settings, and dependencies. Configure allowed hosts and secret settings through environment variables. Use a production WSGI/ASGI server command matching the project.

Do not copy a FastAPI Uvicorn command into a WSGI app unless it is configured with the appropriate worker/interface. Follow the framework's official deployment guidance.

## 6. Environment variables and database

Set values such as `DATABASE_URL`, `DJANGO_SECRET_KEY`, and third-party API keys in Render service settings. Validate required variables when the process starts:

```python
import os

database_url = os.environ.get("DATABASE_URL")
if not database_url:
    raise RuntimeError("DATABASE_URL is required")
```

Never print credential values in logs. For a database, use the connection string and networking settings intended for your deployed service, and apply schema migrations deliberately.

## 7. Verify locally and on Render

```bash
python -m venv .venv
# activate the environment for your operating system
pip install -r requirements.txt
uvicorn main:app --host 0.0.0.0 --port 8000
```

Open `/` and `/health` locally. Then deploy and check the build log for the selected Python version and dependency installation. Check runtime logs for import errors, missing environment variables, or server startup failures.

## 8. Common Python deploy failures

- **`ModuleNotFoundError`:** dependency missing from the manifest or import path is wrong.
- **Cannot import app:** start command's module/object target does not match repository structure.
- **Python version incompatibility:** pin a supported version compatible with dependencies.
- **Port not detected:** bind to `0.0.0.0` and use `$PORT`.
- **Django `DisallowedHost`:** configure allowed hosts for the deployed domain; do not disable host validation broadly.
- **Database connection fails:** verify the variable, network path, database status, and SSL expectations.
- **Build works but app exits:** inspect the start command and runtime logs; install/build success does not prove the application starts.

## Exercises

### Exercise 1: Read `main:app`

What does `uvicorn main:app` refer to?

**Answer:** It imports the variable named `app` from the Python module `main` (normally `main.py`).

### Exercise 2: FastAPI server command

Why does the start command use `--host 0.0.0.0 --port $PORT`?

**Answer:** It listens on the interface reachable by Render and uses the configured service port instead of a local-only fixed port.

### Exercise 3: Framework mismatch

You have a Flask WSGI app but copied a FastAPI/Uvicorn command. What should you do?

**Answer:** Identify the Flask app object and configure a production WSGI-compatible server command following Flask/Render deployment guidance.

## Challenges

### Challenge A: Deploy a health endpoint

Add `/health` to your Python app and return a simple 200 response. Configure it as the service health-check path and test it locally and after deployment.

**Sample answer:** The FastAPI route above returns `{"status":"ok"}`. Keep it quick and do not include secrets or stack traces.

### Challenge B: Fix the import target

Your application is in `app/main.py` and defines `application = FastAPI()`. What should you check in the start command?

**Answer:** The module path and variable name must be `app.main:application` if `app` is importable as a package from the working directory. Confirm package structure and root directory before using it.

## Key takeaways

- Python build commands install the project's declared dependencies.
- The start command must point to the actual module and application object.
- Match WSGI versus ASGI server type to the framework.
- Pin Python intentionally and use environment variables for secrets/configuration.
- Bind the web server to `0.0.0.0` and the service port.

## Further reading

- [Render: Deploy a FastAPI App](https://render.com/docs/deploy-fastapi)
- [Render: Setting Your Python Version](https://render.com/docs/python-version)
- [Render: Deploy a Flask App](https://render.com/docs/deploy-flask)
- [Render: Troubleshooting Python Deploys](https://render.com/docs/troubleshooting-python-deploys)

**Next:** Chapter 008 explains Docker-based services, Dockerfiles, and the tradeoffs versus native runtimes.
