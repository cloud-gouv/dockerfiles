FROM python:3.15-slim@sha256:08a4c22c92b79ec821a7ad49768480039ee5b7accac3955228e75366e30abc8e

# readOnlyRootFilesystem dans la chart : pas de .pyc à écrire.
ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1

WORKDIR /app

COPY app/requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY app/vm_power ./vm_power

USER 65534:65534

ENTRYPOINT ["python", "-m", "vm_power"]
