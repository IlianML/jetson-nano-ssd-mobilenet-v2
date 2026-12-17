# Jetson Nano Object Detection (TensorRT + Docker)

Hardware-accelerated video object detection running on **NVIDIA Jetson Nano (4GB)** using [`jetson-inference`](https://github.com/dusty-nv/jetson-inference) (`detectNet`) inside Docker with **TensorRT FP16** optimization.

## Overview
- **Model:** SSD-MobileNet-v2 (COCO dataset, 91 classes)
- **Inference:** TensorRT (FP16 precision)
- **Video Pipeline:** Hardware-accelerated H.264 decoding and encoding via GStreamer (`omxh264dec` / `omxh264enc`)
- **Environment:** Docker (`dustynv/jetson-inference`) on Jetson Nano 4GB (headless mode supported)

## Demo
<img width="647" height="887" alt="Jetson_demo_Sofia_17Dec26" src="https://github.com/user-attachments/assets/cd0aef5b-a009-460b-ac93-96e3fa174cec" />


## How to Run

### 1. Prepare the input video
If the source video is an iPhone `.MOV` (HEVC), convert it to 8-bit H.264 `.mp4` first:
```bash
ffmpeg -i input.MOV -c:v libx264 -preset fast -crf 20 -pix_fmt yuv420p -c:a aac -movflags +faststart input.mp4
```

Place `input.mp4` in `~/videos/` on the Jetson Nano.

### 2. Optional: Enable max performance (10W mode)
```bash
sudo nvpmodel -m 0
sudo jetson_clocks
```

### 3. Clone and start the Docker container
```bash
git clone --recursive --depth=1 https://github.com/dusty-nv/jetson-inference
cd jetson-inference
./docker/run.sh --volume ~/videos:/videos
```

### 4. Download the model (first run only)
Inside the container:
```bash
cd /jetson-inference/tools
./download-models.sh
# Select: SSD-Mobilenet-v2
```

### 5. Run object detection
```bash
cd /jetson-inference/build/aarch64/bin
./detectnet --headless --network=ssd-mobilenet-v2 --threshold=0.5 /videos/input.mp4 /videos/output.mp4
```
The processed video is saved to `~/videos/output.mp4`. *(The first run takes 2–5 minutes to build the TensorRT FP16 engine cache.)*

## Next Steps
- Export detection results (timestamp, class, confidence, bounding boxes) to CSV/JSON
- Test YOLOv8n / YOLOv5n with TensorRT for improved small-object accuracy
- Extend the pipeline to live RTSP/HTTP camera streams

