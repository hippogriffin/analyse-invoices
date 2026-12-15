FROM python:3.14-slim

ARG SETUPTOOLS_VERSION="84.2.1"

RUN python -m pip install --no-cache-dir --upgrade "setuptools==$SETUPTOOLS_VERSION"

WORKDIR /app

COPY requirements.txt .

RUN pip install -r requirements.txt

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    PIP_NO_CACHE_DIR=1

WORKDIR /srv

# Dependencies first so code edits do not invalidate the install layer.
COPY pyproject.toml ./
COPY app ./app

RUN useradd --create-home --uid 10001 appuser
USER appuser

EXPOSE 3333
HEALTHCHECK --interval=30s --timeout=5s --start-period=10s --retries=3 \
    CMD python -c "import urllib.request,sys; sys.exit(0 if urllib.request.urlopen('http://127.0.0.1:3333/healthz', timeout=3).status == 200 else 1)"

CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "3333"]