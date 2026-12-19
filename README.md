# Memory Lens 🔑

Forgot where you kept your keys, phone or glasses? Upload a short video of your room and ask Memory Lens where something is.

## How it works
- Samples about 1 frame per second from the uploaded video.
- Detects and segments objects with **YOLOE** (prompt-free model with 4,500+ object names).
- A custom-trained YOLO model handles everyday items (glasses, phone, remote control, etc.).
- Tracks which furniture each object was last seen on or near, so you can ask "where is my phone?".
- Simple web UI built with **Gradio**.

## Run
Open `Memory_Lense.ipynb` in Google Colab (T4 GPU recommended) and run all cells. The last cell launches the Gradio app.

## Stack
Python, Ultralytics YOLO / YOLOE, OpenCV, PyTorch, Gradio, Hugging Face datasets
