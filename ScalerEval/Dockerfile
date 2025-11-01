FROM python:3.9-slim

WORKDIR /app

# Copy requirements early for caching
COPY requirements.txt* ./

# Install system dependencies (including AWS CLI)
RUN apt-get update && \
    apt-get install -y --no-install-recommends \
        libgomp1 \
        awscli \
        curl \
        git \
        ca-certificates && \
    rm -rf /var/lib/apt/lists/*

# Install Python dependencies
RUN pip install --no-cache-dir fastapi uvicorn[standard]

# Install app-specific requirements if exists
RUN if [ -f requirements.txt ]; then pip install --no-cache-dir -r requirements.txt; fi

# Copy the rest of the app
COPY . .

# Expose backend port
EXPOSE 10001

# Start FastAPI with auto-reload (for development)
CMD ["uvicorn", "Fastapitest:app", "--reload", "--host", "0.0.0.0", "--port", "10001"]

