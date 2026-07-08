# Ultralytics base with CPU-only PyTorch (~3GB, acceptable for ML workloads)
FROM ultralytics/ultralytics:8.2.0-cpu

WORKDIR /workspace

# Install Python dependencies
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Copy application code
COPY . .

# Pre-download the YOLOv8n model so it's baked into the image
RUN python -c "from ultralytics import YOLO; YOLO('yolov8n.pt')"

# Security: non-root user
RUN useradd -r -s /bin/false appuser && \
    chown -R appuser:appuser /workspace
USER appuser

CMD ["python", "main.py"]
