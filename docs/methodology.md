# Project Methodology

## 1. Input Video
The system takes a recorded CCTV video as input and reads its properties, including duration, frame rate, width, and height.

## 2. Object Detection
YOLO is used to identify objects such as people and vehicles in sampled frames.

## 3. Motion Detection
OpenCV's MOG2 background subtraction algorithm identifies movement between frames.

## 4. Activity Identification
Object detection and motion detection outputs are combined. An interval is considered active when both indicate activity.

## 5. Event Grouping
Nearby active intervals are grouped into events using a configurable time gap. Pre-event and post-event buffers help preserve context around each event.

## 6. Video Extraction
FFmpeg extracts the identified intervals and combines the event clips into a single video.

## 7. Storage Analysis
The system compares the original footage with the extracted event footage and reports the difference in duration and file size.
