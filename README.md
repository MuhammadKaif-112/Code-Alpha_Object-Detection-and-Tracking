# Object Detection and Tracking — CodeAlpha Internship (Task 4)

A real-time object detection and tracking system that processes video input,
detects objects using a pre-trained YOLOv8 model, and tracks each object
across frames with a persistent ID — displaying live bounding boxes, labels,
and tracking IDs.

## Overview

This project demonstrates a real-time computer vision pipeline:

1. **Video input** — reads frames from a video file (or webcam) using OpenCV.
2. **Object detection** — each frame is passed through a pre-trained YOLOv8
   model (`yolov8n.pt`), which detects common objects (people, cars, buses,
   motorcycles, etc.) without requiring any custom training.
3. **Object tracking** — using YOLO's built-in tracking (`model.track()`),
   each detected object is assigned a persistent ID that (mostly) stays
   consistent as the object moves across frames.
4. **Live display** — bounding boxes, object labels, confidence scores, and
   tracking IDs are drawn on each frame and shown in a live window.
5. **Output saving** — the annotated video is saved to disk (`output.mp4`)
   for review or submission.

## Tech Stack

- **Python 3**
- **OpenCV** — video I/O, frame display, video writing
- **Ultralytics YOLOv8** — pre-trained object detection + built-in tracking

## Project Structure

```
Object Detection and Tracking/
│
├── detect.py        # Main script: video input, detection, tracking, display, saving
├── sample.mp4         # Input video (traffic scene)
└── output.mp4          # Saved annotated output (generated after running)
```

## How It Works

```
Video file / Webcam
        │
        ▼
Read frame (OpenCV)
        │
        ▼
YOLOv8 detection + tracking (model.track)
        │
        ▼
Draw boxes, labels, confidence scores, tracking IDs (results.plot())
        │
        ▼
Display live window + save frame to output.mp4
```

## How to Run

```bash
pip install opencv-python ultralytics
python detect.py
```

- A window will open showing the video with detection boxes and tracking IDs.
- Press `q` to stop and save the output.
- The annotated video is saved as `output.mp4` in the project folder.

> The first run downloads the YOLOv8n model file automatically (a few MB) —
> this requires an internet connection just for that one-time download.

## Example Output

Each detected object is labeled like:
```
id:2 car 0.78
id:646 person 0.36
id:667 motorcycle 0.54
```
Where `id` is the tracking ID, followed by the object class and confidence score.


## Known Limitations

- In dense, overlapping scenes (e.g. heavy traffic), the tracker can
  occasionally lose an object for a frame or two due to occlusion, and
  reassign it a new ID when it reappears, instead of keeping the original
  one. More advanced tracking (e.g. DeepSORT with appearance matching) can
  reduce this, at the cost of more complexity and slower processing.
- Detection accuracy depends on video quality, lighting, and object size —
  small or heavily occluded objects may be missed or detected with low
  confidence.
- This uses the "nano" YOLOv8 model for speed; larger YOLOv8 variants
  (s/m/l/x) would be more accurate but slower, which is a tradeoff worth
  choosing based on hardware and use case.

## Author

Muhammad Kaif — BS Artificial Intelligence student, CodeAlpha Internship
## Demo Output

https://github.com/user-attachments/assets/ae7a5f83-10a6-4b8d-b8f1-f5960b4b7f46





