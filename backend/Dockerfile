# Minimal Dockerfile for the Django project (adjust as needed)
FROM python:3.11-slim

ENV PYTHONDONTWRITEBYTECODE=1
ENV PYTHONUNBUFFERED=1

WORKDIR /app

# Copy project files
COPY . /app

# Default command: run Django development server (update for production)
CMD ["python", "backend/manage.py", "runserver", "0.0.0.0:8000"]
