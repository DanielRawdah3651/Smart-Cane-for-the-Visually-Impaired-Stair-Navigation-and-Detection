<h1 align="center">Assistive Smart Cane for Staircase Detection and Safe Navigation</h1>

<p align="center">
  <img width="240" alt="Smart cane prototype" src="https://github.com/user-attachments/assets/0624e8bc-dba6-40ad-91e5-a5d2edae3711" />
</p>

<p align="center">
  <b>Accepted at IEEE Healthcom 2026</b><br />
  Daniel Rawdah and Wafa M. Elmannai · Manhattan University
</p>

---

## Overview
This repository contains the code for a proof-of-concept smart cane that helps visually impaired users detect and navigate staircases. The system combines a lightweight **YOLOv5n** model that detects stairs and handrails with a **vertically mounted LiDAR** that classifies a staircase as ascending or descending and estimates its step count. Both programs run on a **Raspberry Pi 4**.

About 2.2 billion people worldwide have a vision impairment, according to the World Health Organization. Most assistive navigation systems focus on horizontal obstacles, so changes in elevation remain a significant injury risk. RGB-D approaches can measure stairs but are computationally heavy for a cane-mounted embedded device. This project instead pairs a standard USB camera with a single-plane LiDAR rotated to scan vertically.

## Key Results
Both methods were evaluated independently on five indoor staircases.

| Metric | Result |
|---|---|
| YOLOv5n mAP50, stairs | **0.933** |
| YOLOv5n mAP50, handrails | 0.605 |
| YOLOv5n mAP50, overall | 0.769 |
| LiDAR orientation classification | Correct in every trial |
| LiDAR step-count estimate | Within **±1 step** of the true count in every trial |
| Latency (LiDAR vs. YOLO) | 0.0153 s vs. 4.0567 s |

## Contents
- [Hardware](#hardware)
- [System Design](#system-design)
- [Results](#results)
- [Repository Contents](#repository-contents)
- [Setup and Usage](#setup-and-usage)
- [Design Notes](#design-notes)
- [Limitations and Future Work](#limitations-and-future-work)
- [Citation and Acknowledgments](#citation-and-acknowledgments)

## Hardware

| Component | Role |
|---|---|
| Raspberry Pi 4 | Main computer; runs both programs |
| RPLiDAR A1 | Vertically mounted to scan the staircase profile (`/dev/ttyUSB0`) |
| USB camera | Captures an image for stair and handrail detection (device 0) |
| Speaker | Audio prompts via `espeak` and `aplay` |
| Push button | Triggers a capture or measurement (GPIO 22, internal pull-up) |
| Stair LED | Indicates a detected staircase (GPIO 17) |
| Handrail LED | Indicates a detected handrail (GPIO 27) |
| 15 W power supply | Powers the Pi and peripherals |
| 3D-printed mounts, zip ties, wooden staff | Attach all components to the cane |

## System Design
The two sub-methodologies run independently so that each can be evaluated on its own.

### Vision Program (YOLOv5n)
<p align="center">
  <img width="460" alt="Vision program flowchart" src="https://github.com/user-attachments/assets/fb1f1cfc-b918-4597-8a77-4a6d96713de9" /><br />
  <sub><b>Fig. 1.</b> Flowchart of the vision (AI model) program.</sub>
</p>

- The model was trained for 60 epochs on 469 manually labeled images with a 90/10 train/validation split, using a public Kaggle stairs dataset and the Ultralytics training pipeline from EdjeElectronics.
- The five test staircases were excluded from the training data, so testing reflects real-world performance.
- When the button is pressed, the program captures one frame, runs the model, and prints each detection with its confidence. A stair detection lights the stair LED. A handrail detection lights the handrail LED and reports whether the handrail is in the left or right half of the image.
- The paper's design delivers results as spoken alerts. In this repository's code, the speaker announces the button press and inference time, while detections are shown through the LEDs and printed output.

### LiDAR Program (DBSCAN and Linear Regression)
<p align="center">
  <img width="460" alt="LiDAR program flowchart" src="https://github.com/user-attachments/assets/790fd09c-e57a-4123-bc22-043c6d6c942c" /><br />
  <sub><b>Fig. 2.</b> Flowchart of the LiDAR program.</sub>
</p>

- Scan points between 100 mm and 2500 mm are converted to Cartesian coordinates. DBSCAN (`eps` = 80 mm) groups them into clusters and removes background noise.
- A regression line through the clustered points gives the slope, averaged over the last five scans. A slope above +0.5 is labeled ascending, a slope below -0.5 is labeled descending, and values in between are reported as "can't tell."
- The cluster count is the estimated number of steps within the LiDAR's range. The live plot displays the points, regression line, slope, orientation label and cluster count. Pressing the button prints CPU use, memory use and button-to-scan latency.
- The best scans were obtained with the cane held at about 135° from the floor when ascending and about 45° when descending.

<table align="center">
  <tr>
    <td align="center">
      <img width="400" alt="Ascending staircase LiDAR scan" src="images/fig12_lidar_ascending.jpg" /><br />
      <sub><b>Fig. 3.</b> Ascending staircase scan.</sub>
    </td>
    <td align="center">
      <img width="400" alt="Descending staircase LiDAR scan" src="images/fig13_lidar_descending.jpg" /><br />
      <sub><b>Fig. 4.</b> Descending staircase scan.</sub>
    </td>
  </tr>
</table>

## Results
Each program was tested on five indoor staircases, with five upstairs and five downstairs captures per staircase (50 captures per program).

### Vision Model
<table align="center">
  <tr>
    <td align="center">
      <img width="400" alt="Confusion matrix" src="https://github.com/user-attachments/assets/62ebf85d-5bf0-4a40-891b-c53d38a5d20a" /><br />
      <sub><b>Fig. 5.</b> Confusion matrix.</sub>
    </td>
    <td align="center">
      <img width="400" alt="mAP50 results" src="images/fig8_map50.jpg" /><br />
      <sub><b>Fig. 6.</b> mAP50 results.</sub>
    </td>
  </tr>
  <tr>
    <td align="center">
      <img width="300" alt="Upstairs detection example" src="images/fig10_upstairs_detection.jpg" /><br />
      <sub><b>Fig. 7.</b> Example detection, upstairs.</sub>
    </td>
    <td align="center">
      <img width="300" alt="Downstairs detection example" src="images/fig11_downstairs_detection.jpg" /><br />
      <sub><b>Fig. 8.</b> Example detection, downstairs.</sub>
    </td>
  </tr>
</table>

| Staircase | Upstairs stair confidence | Downstairs stair confidence |
|---|---|---|
| 1 | 0.700 | 0.700 |
| 2 | 0.748 | 0.630 |
| 3 | 0.700 | 0.412 |
| 4 | 0.686 | 0.558 |
| 5 | 0.764 | 0.746 |

- Average stair confidence was **72%** upstairs and **61%** downstairs. Handrail confidence was about 36–37% in both directions.
- Precision stayed between 0.9 and 1.0, and recall settled near 0.75.
- Handrails are thin and often blend into the background, so handrail recall was weaker than stair recall. On staircase 4 the handrail was suspended off the ground and was not detected.
- Downstairs frames compress the stairs into the bottom of the image, which likely lowered confidence.

### LiDAR Method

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

### Raspberry Pi Performance

| Metric | Vision (YOLOv5n) | LiDAR |
|---|---|---|
| Average CPU usage | 21.23% | 17.87% |
| Average memory usage | 13.55% | 9.2% |
| Latency | 4.0567 s | 0.0153 s |

Vision latency covers a single-shot capture and the display step, not continuous video.

## Repository Contents

| Path | Description |
|---|---|
| `AI Model Code` | Waits for the button, captures a frame, runs YOLOv5n, drives the stair and handrail LEDs, and prints detections, handrail side, latency, CPU and memory |
| `LiDAR Code -> Orientation of Staircase and Number of Steps Detected` | Streams LiDAR scans, clusters them with DBSCAN, fits a regression line, and plots orientation, slope and cluster count live |
| `images/` | Figures from the paper used in this README |

## Setup and Usage
1. Assemble a Raspberry Pi 4 with Python 3, a USB camera, a speaker, a push button (GPIO 22), two LEDs (GPIO 17 and 27), and an RPLiDAR A1 on `/dev/ttyUSB0`.
2. Install the system packages for audio output:

```bash
sudo apt install espeak alsa-utils
```

3. Install the Python dependencies:

```bash
pip install ultralytics opencv-python numpy psutil rplidar matplotlib scikit-learn scipy RPi.GPIO
```

4. The vision program loads a trained model from a folder named `my_model_ncnn_model`, an NCNN export of the YOLOv5n weights, located in the same directory. To produce one, train a model with the [EdjeElectronics pipeline](https://github.com/EdjeElectronics/Train-and-Deploy-YOLO-Models) and export it to NCNN.
5. Run either program on its own:

```bash
python3 "AI Model Code"
python3 "LiDAR Code -> Orientation of Staircase and Number of Steps Detected"
```

If the wiring differs, edit `BUTTON_PIN`, `STAIR_LED`, `HANDRAIL_LED` and `lidarPort` at the top of the scripts.

## Design Notes
- **Vertical LiDAR.** A single-plane LiDAR normally scans horizontally for obstacles. Rotating it to scan vertically turns it into a staircase profile sensor: the slope and cluster count describe the staircase directly, without a depth camera.
- **Independent programs.** Evaluating the two methods separately gives a clean baseline for each. The LiDAR program is a continuous, low-latency stream, while the vision program is a one-shot capture triggered by the button.

## Limitations and Future Work
**Current limitations**
- The vision and LiDAR programs are not yet combined into one system.
- The handrail class is weak because the dataset is small and was labeled by hand.
- Good LiDAR scans require the cane to be held at specific angles.
- Testing took place in a controlled setting and has not yet involved visually impaired users.

**Planned work**
- Merge the two programs into a single pipeline.
- Train on a larger, more varied dataset (indoor, outdoor, varied lighting), move to a newer YOLO model, and report precision, recall, false-positive and F1 curves.
- Add an IMU to remove the fixed cane-angle requirement.
- Move from the Raspberry Pi 4 to a Jetson Nano for continuous video inference with lower latency.
- Evaluate the system with visually impaired users.

## Citation and Acknowledgments
If you use this work, please cite:

> D. Rawdah and W. M. Elmannai, "Development of an Assistive Smart-Cane for Staircase Detection and Safe Navigation Using Computer Vision and LiDAR Sensing," in *Proc. 2026 IEEE Int. Conf. E-health Networking, Application & Services (Healthcom)*, 2026, accepted for publication.

Developed at Manhattan University with Wafa M. Elmannai. Stairs dataset by Samuel Ayman (Kaggle). Training pipeline by EdjeElectronics (Train-and-Deploy-YOLO-Models). LiDAR interface: Roboticia/RPLidar (MIT License). Raspberry Pi clamp mount by geri1403 on Thingiverse (CC BY-NC-SA 4.0).
