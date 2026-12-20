# Assistive Smart Cane for Staircase Detection and Safe Navigation
<img width="308" height="616" alt="image" src="https://github.com/user-attachments/assets/0624e8bc-dba6-40ad-91e5-a5d2edae3711" />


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

| Component | Role |
|---|---|
| **Raspberry Pi 4** | Main computer. Runs both programs. |
| **RPLiDAR A1** | Vertically mounted to scan the staircase profile (serial port `/dev/ttyUSB0`). |
| **USB camera** | Captures an image for stair and handrail detection (device 0). |
| **Speaker** | Plays audio prompts through `espeak` and `aplay`. |
| **Push button** | Triggers a capture or measurement (GPIO 22, internal pull-up). |
| **Stair LED** | Lights when a staircase is detected (GPIO 17). |
| **Handrail LED** | Lights when a handrail is detected (GPIO 27). |
| **15 W power supply** | Powers the Pi and peripherals. |
| **3D-printed mounts, zip ties, wooden staff** | Attach everything to the cane. |

# How It Works
The two sub-methodologies run independently so each could be evaluated on its own.

## 1. Vision program (YOLOv5n)
<img width="633" height="762" alt="image" src="https://github.com/user-attachments/assets/fb1f1cfc-b918-4597-8a77-4a6d96713de9" />


- The model was trained for 60 epochs on **469 manually labeled images** with a 90/10 train/validation split, using a public stairs dataset from Kaggle and the Ultralytics training pipeline from EdjeElectronics.
- All five test staircases were excluded from the training data, so testing reflects real-world performance.
- When the button is pressed, the program captures one frame, runs the model, and prints each detection with its confidence. A stair detection lights the stair LED, and a handrail detection lights the handrail LED and reports whether the handrail is on the left or right half of the image.
- The paper's design uses spoken alerts ("stairs detected ahead" and the handrail side) so a user can hear the result. In this repo's code, the speaker announces the button press and inference time, and the detection results are shown with the LEDs and printed output.

## 2. LiDAR program (DBSCAN + linear regression)
<img width="620" height="737" alt="image" src="https://github.com/user-attachments/assets/790fd09c-e57a-4123-bc22-043c6d6c942c" />


- Scan points between 100 mm and 2500 mm are converted to x/y coordinates, then DBSCAN (`eps` = 80 mm) groups them into clusters, which removes background noise around the sensor.
- A regression line through the clustered points gives the slope, averaged over the last 5 scans. A slope above +0.5 is labeled ascending, below -0.5 is descending, and anything in between is "can't tell."
- The number of clusters is the estimated step count within the LiDAR's range. The live plot shows the points, regression line, slope, label and cluster count. Pressing the button prints CPU use, memory use, and button-to-scan latency.
- For the best scans, the cane is held at about **135 degrees** from the floor for upstairs and about **45 degrees** for downstairs.

<p align="center">
  <img width="450" alt="Ascending staircase LiDAR scan with regression line and clusters" src="images/fig12_lidar_ascending.jpg" />
  <img width="450" alt="Descending staircase LiDAR scan with regression line and clusters" src="images/fig13_lidar_descending.jpg" />
</p>

# Results
Both programs were tested on **five indoor staircases**, with five upstairs and five downstairs captures each (50 captures per program).

## Vision model
<img width="768" height="597" alt="image" src="https://github.com/user-attachments/assets/62ebf85d-5bf0-4a40-891b-c53d38a5d20a" />

<img width="500" alt="mAP50 score for the YOLOv5n model" src="images/fig8_map50.jpg" />

<p align="left">
  <img width="300" alt="Upstairs detection example" src="images/fig10_upstairs_detection.jpg" />
  <img width="300" alt="Downstairs detection example" src="images/fig11_downstairs_detection.jpg" />
</p>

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
| `AI Model Code` | Waits for the button, captures a frame, runs the YOLOv5n model, lights the stair and handrail LEDs, and prints detections, side of the handrail, latency, CPU and memory. |
| `LiDAR Code -> Orientation of Staircase and Number of Steps Detected` | Streams LiDAR scans, clusters them with DBSCAN, fits a regression line, and shows orientation, slope and cluster count on a live plot. |
| `images/` | Figures from the paper used in this README. |

# How To Build and Run
1. Set up a Raspberry Pi 4 with Python 3, a USB camera, a speaker, a push button (GPIO 22), two LEDs (GPIO 17 and 27), and an RPLiDAR A1 on `/dev/ttyUSB0`.
2. Install the system packages for audio output:

```bash
sudo apt install espeak alsa-utils
```

3. Install the Python dependencies:

```bash
pip install ultralytics opencv-python numpy psutil rplidar matplotlib scikit-learn scipy RPi.GPIO
```

4. The vision program loads a trained model from a folder named `my_model_ncnn_model` (an NCNN export of the YOLOv5n weights) in the same directory. Train your own with the [EdjeElectronics pipeline](https://github.com/EdjeElectronics/Train-and-Deploy-YOLO-Models) and export it, or place the exported folder next to the script.
5. Run the vision program or the LiDAR program on its own:

```bash
python3 "AI Model Code"
python3 "LiDAR Code -> Orientation of Staircase and Number of Steps Detected"
```

If your wiring differs, change `BUTTON_PIN`, `STAIR_LED`, `HANDRAIL_LED` and `lidarPort` at the top of the scripts.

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
Developed at Manhattan University with Wafa Elmannai. Dataset: "Stairs" by Samuel Ayman (Kaggle). Training pipeline: EdjeElectronics, Train-and-Deploy-YOLO-Models. RPLiDAR library: Roboticia/RPLidar (MIT License). Pi clamp mount: geri1403 on Thingiverse (CC BY-NC-SA 4.0).
