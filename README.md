# AI-Based Intelligent Event-Triggered CCTV Recording & Storage Optimisation

An AI-powered video processing system that identifies meaningful activity in CCTV footage and extracts only the relevant portions, reducing unnecessary video storage.

## Project Overview


Traditional CCTV systems continuously record footage, including long periods of inactivity. This project combines object detection and motion detection to identify active intervals and retain only relevant video segments.

The prototype uses YOLO for object detection, OpenCV for motion detection, and FFmpeg for video extraction and processing.

## Objectives

- Detect meaningful activity in CCTV footage.
- Identify people, vehicles, animals, and other supported object classes.
- Combine object detection with motion detection to reduce false triggers.
- Identify the start and end timestamps of activity.
- Extract relevant video segments while excluding inactive periods.
- Compare original and processed video storage requirements.
- Generate event metadata and timestamp reports.

## System Architecture

```text
Input CCTV Video
       |
       v
Video Preprocessing
       |
       +----------------------+
       |                      |
       v                      v
 YOLO Object Detection   OpenCV Motion Detection
       |                      |
       +----------+-----------+
                  |
                  v
       Activity Identification
                  |
                  v
         Event Grouping
                  |
                  v
       Timestamp Calculation
                  |
                  v
       FFmpeg Clip Extraction
                  |
                  v
       Combined Event Video
                  |
                  v
       Storage Comparison
```

## Technology Stack

- **Python** – Core implementation
- **YOLO (Ultralytics)** – Object detection
- **OpenCV** – Motion detection and video processing
- **FFmpeg** – Video clipping, encoding, and concatenation
- **Pandas** – Event metadata and storage reports
- **Google Colab** – Development and execution environment

## Methodology

### 1. Video Input
The system accepts a recorded CCTV video for offline processing.

### 2. Object Detection
YOLO identifies supported objects such as people and vehicles in sampled video frames.

### 3. Motion Detection
OpenCV's MOG2 background subtraction algorithm identifies movement in the video.

### 4. Activity Identification
Object detection and motion detection results are combined to identify meaningful activity. This helps reduce triggers caused by background movement alone.

### 5. Event Grouping
Consecutive active intervals are grouped into events. Configurable pre-event and post-event buffers help retain relevant footage around detected activity.

### 6. Clip Extraction
FFmpeg extracts the identified event intervals and combines them into a single output video.

### 7. Storage Analysis
The system compares the original footage duration and file size against the extracted event footage and generates reports.

## Configuration

The prototype includes configurable parameters such as:

- Object detection confidence threshold
- Motion detection threshold
- Event merging gap
- Pre-event buffer
- Post-event buffer
- Frame sampling interval

## Outputs

The prototype generates:

- Combined event video containing detected activity
- Individual event clips
- Event details and timestamps in CSV format
- Object detection summary
- Activity timeline
- Storage comparison report
- Processing summary

## Evaluation

The prototype can be evaluated using:

- Original video duration
- Number of detected events
- Event start and end timestamps
- Total extracted video duration
- Storage before and after processing
- Percentage of inactive footage excluded
- Observed false triggers and missed detections

## Current Scope and Limitations

- The current implementation is an offline video-processing prototype.
- Continuous RTSP stream processing and live rolling-buffer recording are not part of the current baseline.
- Detection performance depends on video quality, lighting, camera angle, and object visibility.
- Motion detection may be affected by shadows, weather, and background movement.
- Event timestamps and detection results should be validated against annotated footage for formal accuracy evaluation.

## Repository Structure

```text
zeex_cctv_extraction_task/
├── README.md
├── notebooks/
│   └── ZeexAI_CCTV_Event_Triggered_Recording.ipynb
├── requirements.txt
├── .gitignore
├── config/
│   └── config.json
└── docs/
    ├── methodology.md
    ├── evaluation.md
    └── limitations.md
```

## Installation and Execution

### 1. Clone the Repository

```bash
git clone https://github.com/Vrushti2005/zeex_cctv_extraction_task.git
cd zeex_cctv_extraction_task
```

### 2. Install Dependencies

```bash
pip install -r requirements.txt
```

FFmpeg must also be installed and available in the system PATH.

### 3. Run the Notebook

Open the notebook:

`notebooks/CCTV_Event_Recording.ipynb`

The notebook is designed to run in Google Colab. Upload the input CCTV video when prompted and execute the cells sequentially.

### 4. View the Outputs

After processing, the notebook generates the extracted event video, event timestamps, and storage comparison reports.


