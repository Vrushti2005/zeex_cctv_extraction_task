# Limitations and Future Improvements

## Current Limitations

1. **Offline Processing:** The current prototype processes recorded video files rather than continuously monitoring live CCTV streams.

2. **Detection Errors:** YOLO may miss objects because of poor lighting, occlusion, distance, or low video quality.

3. **Motion-Based False Triggers:** Shadows, weather, camera movement, and lighting changes can affect background subtraction.

4. **Detection Gaps:** Brief interruptions in object detection may split a continuous activity into multiple events.

5. **Camera Dependency:** Detection performance can vary depending on camera angle, resolution, and environment.

6. **Storage Comparison:** File-size reduction depends on the output encoding settings and should be evaluated using consistent comparison conditions.

## Future Improvements

- Support for live RTSP CCTV streams.
- Rolling pre-event video buffer.
- Improved tracking to maintain object identity across frames.
- Better handling of temporary detection gaps.
- More robust filtering of lighting and environmental changes.
- Edge-device deployment for real-time processing.
- Evaluation using manually annotated ground-truth footage.
