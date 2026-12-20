# Assistive Smart Cane for Staircase Detection and Safe Navigation
[<!-- Hero image: drag a photo of the full cane into the GitHub editor and paste the generated <img> tag here -->
<!-- <img width="900" alt="Smart cane prototype" src="IMAGE_URL" /> -->](https://d2z0o16i8xm8ak.cloudfront.net/web/direct-files/fd9d6536d133c7705a968aa83c91776e/ec940306-b314-4236-b4be-f6a47b1c3319/5bbb6b232c044b8b98355b95fa37b35c.jpg?Policy=eyJTdGF0ZW1lbnQiOlt7IlJlc291cmNlIjoiaHR0cHM6Ly9kMnowbzE2aTh4bThhay5jbG91ZGZyb250Lm5ldC93ZWIvZGlyZWN0LWZpbGVzL2ZkOWQ2NTM2ZDEzM2M3NzA1YTk2OGFhODNjOTE3NzZlL2VjOTQwMzA2LWIzMTQtNDIzNi1iNGJlLWY2YTQ3YjFjMzMxOS81YmJiNmIyMzJjMDQ0YjhiOTgzNTViOTVmYTM3YjM1Yy5qcGc~KiIsIkNvbmRpdGlvbiI6eyJEYXRlTGVzc1RoYW4iOnsiQVdTOkVwb2NoVGltZSI6MTc5ODQxNDE2MX19fV19&Signature=gp8BGykWrbuxMrZ7yTCfVUrgkLVaxHE4T~1SUPRb~nnrVZsJfVyXaaprYYGM-0PYCcc7w6l6SogTcCHZB0PBfGPBlfvSDkZS7qO8ZVnoVU6AT4fST8pIOCFYRc7OvbMqQ-~1ElT2tgH78gWHn9~4Y3V3Ydj4vda5cFCIuC4e7WmoZHIcAZ7Ne0a7MUg1nczs10Y1oo8veBnj0UmnT09kKpTswKkimGXbmC32q09rnCKyh3en9fpKtFCDQY3ues3EwDGW5bnGUCr1hd54-x9wRDCwXXzcRDE4bU9PfL9Oa8Lve3LuusUzaKJi2837JsdJz03SRoFx-oQE2RQsTgGb1w__&Key-Pair-Id=K1BF7XGXAIMYNX)

# About
This repo contains the code for a proof-of-concept smart cane that helps visually impaired users detect and navigate staircases. It combines a lightweight **YOLOv5n** vision model (stairs and handrails) with a **vertically mounted LiDAR** that classifies a staircase as ascending or descending and estimates the step count, all running on a **Raspberry Pi 4**.

This work is an **accepted paper at the 2026 IEEE International Conference on E-health Networking, Application & Services (Healthcom)**: D. Rawdah and W. M. Elmannai, "Development of an Assistive Smart-Cane for Staircase Detection and Safe Navigation Using Computer Vision and LiDAR Sensing."

| Result | Value |
|---|---|
| YOLOv5n mAP50, stairs | **0.933** |
| YOLOv5n mAP50, handrails | 0.605 |
| YOLOv5n mAP50, overall | 0.769 |
| LiDAR orientation classification | Correct in every trial (ascending vs. descending) |
| LiDAR step-count estimate | Within **±1 step** of the true count in every trial |
| LiDAR vs. YOLO latency | 0.0153 s vs. 4.0567 s (about 265x faster) |

# Why Stairs?
About 2.2 billion people worldwide have a vision impairment, according to the World Health Organization. Most assistive navigation systems focus on horizontal obstacles, so changes in elevation such as stairs remain a real injury risk. RGB-D camera approaches can measure stairs, but they are computationally heavy for a lightweight embedded device like a cane. This project explores a cheaper alternative: a standard USB camera plus a single-plane LiDAR turned vertical.

# Hardware
<!-- <img width="800" alt="Hardware overview" src="IMAGE_URL" /> -->

| Component | Role |
|---|---|
| **Raspberry Pi 4** | Main computer. Runs both programs. |
| **RPLiDAR A1** | Vertically mounted to scan the staircase profile. |
| **USB camera** | Captures an image for stair and handrail detection. |
| **Speaker** | Gives the user audio feedback. |
| **Push button** | Triggers a capture or stops the program. |
| **15 W power supply** | Powers the Pi and peripherals. |
| **3D-printed mounts, zip ties, wooden staff** | Attach everything to the cane. |

# How It Works
The two sub-methodologies run independently so each could be evaluated on its own.

## 1. Vision program (YOLOv5n)
```mermaid
flowchart LR
    A[Camera ready] --> B[User presses button]
    B --> C[Capture image]
    C --> D[YOLOv5n inference]
    D --> E{Stairs found?}
    E -- Yes --> F["Audio: 'Stairs detected ahead'"]
    D --> G{Handrail found?}
    G -- Yes --> H["Audio: 'Handrail on the left/right'"]
```

- The model was trained for 60 epochs on **469 manually labeled images** with a 90/10 train/validation split, using a public stairs dataset from Kaggle and the Ultralytics training pipeline from EdjeElectronics.
- All five test staircases were excluded from the training data, so testing reflects real-world performance.
- Handrail audio tells the user which side the handrail is on, so they know when they can grab something besides the cane.

## 2. LiDAR program (DBSCAN + linear regression)
```mermaid
flowchart LR
    A[LiDAR streams scan] --> B[DBSCAN clustering removes noise]
    B --> C[Linear regression through clusters]
    C --> D{Slope sign}
    D -- Positive --> E["Audio: 'Staircase is ascending'"]
    D -- Negative --> F["Audio: 'Staircase is descending'"]
    B --> G[Cluster count = step estimate]
```

- DBSCAN groups the scan points into clusters, which removes background noise around the sensor.
- A regression line through the clusters gives the slope. The sign of the slope tells ascending from descending.
- The number of clusters is the estimated step count within the LiDAR's range.
- For the best scans, the cane is held at about **135 degrees** from the floor for upstairs and about **45 degrees** for downstairs.

<!-- Upload Fig. 12 and Fig. 13 (raw scan vs. proposed program) here -->
<!-- <img width="500" alt="Ascending LiDAR scan" src="IMAGE_URL" /> <img width="500" alt="Descending LiDAR scan" src="IMAGE_URL" /> -->

# Results
Both programs were tested on **five indoor staircases**, with five upstairs and five downstairs captures each (50 captures per program).

## Vision model
<!-- Upload Fig. 8 (mAP50), Fig. 9 (confusion matrix), Fig. 10-11 (example detections) here -->

| Staircase | Upstairs stair confidence | Downstairs stair confidence |
|---|---|---|
| 1 | 0.700 | 0.700 |
| 2 | 0.748 | 0.630 |
| 3 | 0.700 | 0.412 |
| 4 | 0.686 | 0.558 |
| 5 | 0.764 | 0.746 |

- Average stair confidence was **72% upstairs** and **61% downstairs**. Handrail confidence was about 36 to 37% in both directions.
- Precision stayed between 0.9 and 1.0, and recall settled near 0.75.
- Stairs are large and easy to see, while handrails are thin and often blend into the background, so handrail recall was weaker. In staircase 4 the handrail was suspended off the ground and was not detected at all.
- Downstairs frames compress the stairs into the bottom of the image, which likely lowered confidence.

## LiDAR method

| Staircase | Direction | Predicted direction | True steps in range | Avg. predicted steps |
|---|---|---|---|---|
| 1 | Up | Up | 5 | 5.8 |
| 1 | Down | Down | 5 | 5.0 |
| 2 | Up | Up | 5 | 5.6 |
| 2 | Down | Down | 5 | 5.2 |
| 3 | Up | Up | 5 | 4.0 |
| 3 | Down | Down | 5 | 5.4 |
| 4 | Up | Up | 5 | 5.0 |
| 4 | Down | Down | 5 | 5.2 |
| 5 | Up | Up | 5 | 5.4 |
| 5 | Down | Down | 5 | 5.2 |

## Raspberry Pi performance

| Metric | Vision (YOLOv5n) | LiDAR |
|---|---|---|
| Average CPU usage | 21.23% | 17.87% |
| Average memory usage | 13.55% | 9.2% |
| Latency | 4.0567 s | 0.0153 s |

The vision latency includes the single-shot capture and the display step on the Pi, so it is not a continuous-video frame rate.

# Repository Contents

| File | Description |
|---|---|
| `AI Model Code` | Runs YOLOv5n on a captured image and speaks the stair and handrail results. |
| `LiDAR Code -> Orientation of Staircase and Number of Steps Detected` | Streams LiDAR data, clusters it with DBSCAN, fits a line, and reports orientation and step count. |

# How To Build and Run
1. Set up a Raspberry Pi 4 with Python 3, a USB camera, a speaker, a push button, and an RPLiDAR A1.
2. Install the dependencies:

```bash
pip install ultralytics opencv-python numpy scikit-learn rplidar
```

3. Run the vision program or the LiDAR program on its own:

```bash
python3 "AI Model Code"
python3 "LiDAR Code -> Orientation of Staircase and Number of Steps Detected"
```

Adjust the camera index, button GPIO pin, serial port for the LiDAR, and the model weights path to match your setup.

# Design Information
Here I want to document the design decisions and limitations behind the prototype.

### Why a vertical LiDAR?
- A single-plane LiDAR normally scans horizontally for obstacles. Turning it vertical turns it into a staircase profile sensor, and the slope and clusters describe the staircase directly without an expensive depth camera.

### Why two independent programs?
- Evaluating them separately gives a clean baseline for each. The LiDAR is a continuous, low-latency stream, while the camera is a one-shot capture triggered by the button.

### Limitations
- The two programs are not yet combined into one system.
- The handrail class is weak because the dataset is small and was labeled by hand.
- The cane has to be held at specific angles for good scans.
- Testing was done in a controlled setting, not yet with visually impaired users.

# Future Work
- Merge the vision and LiDAR programs into one pipeline.
- Train on thousands of labeled images across indoor, outdoor, and varied lighting, and upgrade to YOLOv11 or a similar model. Add precision, recall, false-positive, and F1 curve reporting.
- Add an **IMU** to remove the fixed cane-angle constraint.
- Move from the Raspberry Pi 4 to a **Jetson Nano** for continuous video inference with lower CPU load and latency.
- Test with visually impaired users.

# Acknowledgments
Developed at Manhattan University with Wafa Elmannai. Dataset: "Stairs" by Samuel Ayman (Kaggle). Training pipeline: EdjeElectronics, Train-and-Deploy-YOLO-Models. RPLiDAR library: Roboticia/RPLidar. Pi clamp mount: geri1403 on Thingiverse (CC BY-NC-SA 4.0).
