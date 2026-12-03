FROM python:3.12-slim

# Git is required for the DVC + Git workflow.
RUN apt-get update && apt-get install -y --no-install-recommends git ca-certificates \
    && rm -rf /var/lib/apt/lists/*

COPY requirements.txt /tmp/requirements.txt
RUN pip install --no-cache-dir -r /tmp/requirements.txt

# Non-root notebook user; adjust UID/GID on Linux if needed.
ARG NB_UID=1000
ARG NB_GID=1000
RUN groupadd -o -g ${NB_GID} student \
    && useradd -o -m -u ${NB_UID} -g student -s /bin/bash student \
    && mkdir -p /workspace && chown student:student /workspace
ENV HOME=/home/student PYTHONUNBUFFERED=1
USER student
WORKDIR /workspace
EXPOSE 8888
CMD ["jupyter", "notebook", "--ip=0.0.0.0", "--port=8888", "--no-browser", "--ServerApp.root_dir=/workspace", "--ServerApp.port_retries=0"]
