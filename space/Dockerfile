FROM python:3.11-slim
RUN apt-get update && apt-get install -y --no-install-recommends ffmpeg && rm -rf /var/lib/apt/lists/*
RUN useradd -m -u 1000 user
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir torch torchaudio --index-url https://download.pytorch.org/whl/cpu \
 && pip install --no-cache-dir -r requirements.txt
USER user
ENV HOME=/home/user WORK_DIR=/tmp/azl-jobs TORCH_HOME=/home/user/.cache/torch
# download the model at build time so the first job doesn't wait
RUN python -c "from demucs.pretrained import get_model; get_model('htdemucs')"
COPY --chown=user . .
EXPOSE 7860
CMD ["uvicorn", "app:app", "--host", "0.0.0.0", "--port", "7860"]
