FROM python:3.10-slim

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    PIP_NO_CACHE_DIR=1 \
    PIP_DISABLE_PIP_VERSION_CHECK=1 \
    PORT=10000

WORKDIR /app

RUN groupadd --system app && useradd --system --gid app --create-home app

COPY Docker/requirements-prod.txt .
RUN pip install --no-cache-dir -r requirements-prod.txt

COPY --chown=app:app app.py .
COPY --chown=app:app src ./src
COPY --chown=app:app templates ./templates
COPY --chown=app:app artifacts/model.pkl artifacts/preprocessor.pkl ./artifacts/

RUN mkdir -p /app/logs && chown -R app:app /app

USER app

EXPOSE 10000

CMD ["sh", "-c", "exec gunicorn --bind 0.0.0.0:${PORT:-10000} --workers 1 --threads 4 --timeout 120 --access-logfile - app:app"]
