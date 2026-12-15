FROM python:3.14-slim

ARG SETUPTOOLS_VERSION="84.2.1"

RUN python -m pip install --no-cache-dir --upgrade "setuptools==$SETUPTOOLS_VERSION"

WORKDIR /app

COPY requirements.txt .

RUN pip install -r requirements.txt

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    PIP_NO_CACHE_DIR=1

COPY pyproject.toml ./
COPY app ./app

COPY static /app/static

RUN useradd --create-home --uid 10001 appuser
USER appuser

EXPOSE 8000

CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
