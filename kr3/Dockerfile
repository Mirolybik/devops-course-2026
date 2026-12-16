FROM python:3.12-slim

LABEL org.opencontainers.image.source="https://github.com/Mirolybik/devops-course-2026"
LABEL org.opencontainers.image.description="DevOps CI/CD sample application"

RUN useradd --system --no-create-home app

WORKDIR /app

COPY app/requirements.txt ./requirements.txt
RUN pip install --no-cache-dir -r requirements.txt

COPY app/ ./app/

USER app

EXPOSE 5000
CMD ["gunicorn", "--bind", "0.0.0.0:5000", "--access-logfile", "-", "app.app:app"]
