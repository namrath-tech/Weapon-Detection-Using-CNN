# Weapon Detection Using Convolutional Neural Network (CNN)

## Project Overview

Weapon Detection Using Convolutional Neural Network (CNN) is a computer-vision project focused on identifying weapons in images and surveillance video. The goal is to support security monitoring by detecting possible weapons and notifying the user so that the situation can be reviewed.

The project report describes CNN-based object-detection approaches, including **Single Shot Detector (SSD)** and **Faster R-CNN**, and discusses the trade-off between detection speed and accuracy. The documented application also includes a Python server interface with registration and login, along with Telegram Bot notifications for detection alerts.

> **Important:** This project is an academic prototype. Its predictions should not be treated as proof of a threat or used as the sole basis for security or law-enforcement decisions. Human verification is required.

## Objectives

- Explore automated weapon detection in images and surveillance video.
- Use computer-vision and CNN-based techniques to identify possible weapons.
- Prepare input images through preprocessing before model analysis.
- Display detection results to the user.
- Send an alert through a Telegram Bot when a weapon is detected, as described in the project report.

## Main Features Described in the Report

- **Image/video input:** Accepts visual input from surveillance footage or recorded media.
- **Image preprocessing:** Includes resizing, normalization and image conversion steps.
- **Feature extraction and detection:** Uses CNN-based processing; SSD and Faster R-CNN are the approaches discussed in the report.
- **User interface:** A Python application with registration and login pages.
- **Telegram notifications:** Sends a message to the configured Telegram Bot when a weapon is detected.
- **Detection examples:** The report shows results for rifle, axe and handgun categories.

## Methodology

The project report outlines the following workflow:

1. **Dataset collection** – Gather positive samples containing weapons and negative samples without weapons.
2. **Preprocessing** – Extract video frames where applicable, resize and normalize images, and apply suitable augmentation.
3. **Feature extraction** – Use CNN layers to learn visual features from the preprocessed images.
4. **Classification/detection** – Analyze the learned features to identify possible weapon objects.
5. **Analysis and evaluation** – Review predictions and evaluate detection using appropriate measures such as precision, recall and mean Average Precision (mAP).

### CNN Building Blocks

- **Convolution layer:** Applies filters to an image to learn visual patterns.
- **Pooling layer:** Reduces feature-map dimensions; the report discusses max pooling and average pooling.
- **Activation layer:** The report describes ReLU activation, which keeps positive values and suppresses negative values.

## System Workflow

```text
Image / Video Input
        |
        v
Image Preprocessing
        |
        v
CNN Feature Extraction
        |
        v
Weapon Detection / Classification
        |
        v
Display Detection Result
        |
        v
Telegram Alert (when configured and detection occurs)
```

## Technologies and Tools

The report identifies the following:

- **Programming language:** Python
- **Application interface:** Flask is mentioned in the implementation chapter
- **Deep learning/computer vision:** CNN-based detection; SSD and Faster R-CNN are discussed
- **Operating system used:** Windows 11
- **Python version stated in report:** Python 3.7
- **Notification integration:** Telegram Bot

The exact package versions and complete dependency list should be taken from the project's source code and environment.

## Hardware and Software Requirements

### Hardware stated in the report

- Intel i5 processor, 2.4 GHz
- 4 GB / 8 GB RAM
- 100 GB hard disk

### Software stated in the report

- Windows 11
- Python 3.7
- IDLE (Python 3.7)

Other packages may be required depending on the implementation in the source files.

## Application Usage

The report describes the following application flow:

1. Run the application's Python entry-point file.
2. Register an account using an email address and password.
3. Log in using the registered credentials.
4. Configure the Telegram Bot details in the application, if Telegram alerts are enabled.
5. Run the detection workflow with the supported image or video input.
6. Review the displayed detection output. If a weapon is detected and Telegram integration is configured, an alert is sent to the Bot.

**Note:** The exact Python filename, command, input format and configuration steps depend on the source code included in this repository. Update this section after checking your actual project files.

## Results

The project report includes example detection outputs for:

- Rifle
- Axe
- Handgun

It also shows the registration and login pages and a Telegram Bot detection-alert example.

No verified numerical accuracy, precision, recall, FPS or mAP value is stated here. Add measured results only after confirming them from your own testing.

## Repository Structure

The structure below is a suggested example. Change it to match the files you actually upload.

```text
Weapon-Detection-Using-CNN/
│
├── app.py                  # Example application entry point
├── requirements.txt        # Python dependencies
├── README.md
├── .gitignore
├── models/                 # Trained model files, if included
├── dataset/                # Dataset, if redistribution is permitted
├── static/                 # Static web assets, if used
└── templates/              # HTML templates, if used
```

Do not create empty folders just to match this example. Keep your existing project structure and update the names and descriptions to match your code.

## Setup and Execution

1. Clone this repository:

   ```bash
   git clone https://github.com/<your-username>/<your-repository-name>.git
   ```

2. Move into the project directory:

   ```bash
   cd <your-repository-name>
   ```

3. (Recommended) Create and activate a virtual environment:

   ```bash
   python -m venv venv
   ```

   On Windows:

   ```bash
   venv\Scripts\activate
   ```

4. Install dependencies, if a `requirements.txt` file is provided:

   ```bash
   pip install -r requirements.txt
   ```

5. Run the actual application entry-point file. For example, if your source code uses `app.py`:

   ```bash
   python app.py
   ```

   Replace `app.py` with the correct filename if your project uses a different entry point.

## Telegram Bot Configuration and Security

- Configure your Telegram Bot token and chat ID using environment variables or a local configuration file that is excluded from Git.
- **Never commit your Telegram Bot token, passwords, API keys or other credentials to GitHub.**
- If a token has already been uploaded publicly, revoke it and generate a new one.
- Do not upload private surveillance footage or datasets unless you have permission to share them.

## Limitations

- Detection quality depends on the dataset, image quality, lighting, camera angle and object visibility.
- False positives and missed detections are possible.
- Real-world performance must be evaluated on representative data before any operational use.
- This repository should be treated as an academic project and not as a production-ready security system.

## Future Enhancements

The project report proposes the following possible improvements:

- Real-time implementation using Mask R-CNN.
- Evaluate approaches with a unified metric such as mean Average Precision (mAP).
- Detect more weapon categories and investigate distinguishing real from fake weapons.
- Explore pose estimation and human key-point estimation for handheld-gun detection.
- Explore ensemble approaches combining instance segmentation and human key-point estimation.
- Deploy a model API for CCTV or drone use, including a Raspberry Pi platform.
- Investigate faster architectures such as MobileNet.
- Explore RNN-based approaches for automated annotation.

## Acknowledgement

This README is based on the project report **"Weapon detection using Convolution Neural Network."** Please update the repository structure, commands, dependency list, dataset details and measured evaluation results to match the implementation you are publishing.

---

**Disclaimer:** This project is intended for educational and research purposes. Automated detections can be incorrect and must be independently verified by a qualified human reviewer.
