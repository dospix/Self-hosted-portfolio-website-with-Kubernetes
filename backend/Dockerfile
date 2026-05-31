ARG PYTHON_VERSION=3.12.2
FROM python:${PYTHON_VERSION}-slim

WORKDIR /app

COPY python-site-packages.txt .
RUN pip install --no-cache-dir -r python-site-packages.txt

COPY . .

EXPOSE 8000

CMD ["gunicorn", "--bind", "0.0.0.0:8000", "--workers", "1", "--timeout", "120", "server:app"]
