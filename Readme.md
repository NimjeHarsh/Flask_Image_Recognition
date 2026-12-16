# Hand Digit Image Recognition — Software Quality & CI

An academic software quality project that enhances an existing Flask web application for recognizing hand-sign digits from uploaded images using a trained Keras/TensorFlow model.

## My contributions

- Configured a reproducible Python 3.10 development environment and resolved dependency issues.
- Improved application reliability and configuration handling.
- Used GitHub Actions to automate testing and code quality checks.
- Worked with unit, integration and acceptance tests using pytest.
- Improved linting with Pylint and added SonarCloud analysis configuration.
- Added CSRF protection, environment-based secret configuration and disabled debug mode for normal execution.

During coursework, the local test suite reported 22 passing tests and a Pylint score of 10/10. See the [Actions tab](https://github.com/NimjeHarsh/Flask_Image_Recognition/actions) for workflow results.

## Technologies

Python 3.10, Flask, TensorFlow/Keras, NumPy, Pillow, Bootstrap, pytest, Pylint, GitHub Actions and SonarCloud.

## Local setup (Windows PowerShell)

The project uses dependency versions from the academic environment. Use Python 3.10 for compatibility and an isolated virtual environment.

```powershell
git clone https://github.com/NimjeHarsh/Flask_Image_Recognition.git
cd Flask_Image_Recognition
py -3.10 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
$env:FLASK_SECRET_KEY = python -c "import secrets; print(secrets.token_hex(32))"
python app.py
```

Open http://127.0.0.1:9000 in your browser. Select a sample image from the `test_images` directory and submit it to view the prediction.

Use a newly generated local secret when starting a new development session; do not commit it to Git.

## Testing

```powershell
python -m pytest -v
```

GitHub Actions workflows are located in `.github/workflows/`.

## Project context and attribution

This is a Conestoga College Software Quality III (Fall 2026) academic project based on an existing application. The [original Hand Digit Image Recognition repository](https://github.com/Sachin-crypto/Flask_Image_Recognition) is credited for the base application and model. My work focuses on software quality, build configuration, testing, reliability and maintenance rather than creating the original model.

Original application demonstration: https://user-images.githubusercontent.com/72191416/201943098-c8f5fd8b-ec7d-4e5d-883d-8b69109b946f.mp4

This version is intended for local educational use, not production deployment.
