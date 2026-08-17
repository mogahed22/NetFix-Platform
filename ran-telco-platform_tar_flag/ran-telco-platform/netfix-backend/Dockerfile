FROM python:3.11-slim

WORKDIR /app

RUN apt-get update && apt-get install -y --no-install-recommends \
    build-essential \
    curl \
    git \
    && rm -rf /var/lib/apt/lists/*

COPY pyproject.toml .
COPY src ./src

RUN pip install --no-cache-dir hatchling && \
    pip install --no-cache-dir -e .

EXPOSE 8000

CMD ["uvicorn", "netfix_backend.api.main:app", "--host", "0.0.0.0", "--port", "8000"]
