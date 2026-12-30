# Evaluation

The prototype is evaluated by processing a recorded CCTV video and analysing the detected activity intervals.

## Evaluation Metrics

| Metric | Description |
|---|---|
| Original video duration | Total duration of the input footage |
| Number of events | Total activity events identified |
| Event timestamps | Start and end times of detected events |
| Extracted duration | Total duration of retained footage |
| Original file size | Size of the input video |
| Output file size | Size of the extracted event video |
| Duration reduction | Percentage of footage excluded |
| Storage reduction | Difference in file size, reported with encoding details |

## Validation Scenarios

- Video containing no meaningful activity.
- Video containing a single activity event.
- Video containing multiple activity events.
- Footage containing people and vehicles.
- Brief detection gaps within an ongoing event.
- Background movement caused by shadows or lighting changes.

## Reporting

The system generates event-level timestamps and storage comparison reports. False triggers and missed detections should also be recorded during manual validation.

Detection accuracy should only be reported when compared against manually annotated ground-truth events.
