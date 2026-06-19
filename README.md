# Hierarchical Edge-AI Framework for Automated Traffic Enforcement (HEAF)

HEAF is an edge-native computer vision framework engineered for real-time traffic violation detection, vehicle classification, and forensic plate extraction within unstructured, high-density urban environments. 

This repository outlines the structural approach, technical methodology, deployment assumptions, and evaluation strategies for implementing HEAF on municipal camera networks.

---

## 1. Proposed Approach

Conventional automated traffic enforcement frameworks generally assume orderly traffic flow, distinct lane demarcations, and clear environmental conditions. When deployed in highly congested metropolitan areas, these monolithic architectures encounter severe edge cases: lane-splitting, extreme vehicle mix, and severe occlusion.

HEAF approaches this by moving processing intelligence directly to localized edge sensors and splitting the computer vision workload into a **dual-speed hierarchical pipeline**:

1. **The Fast Gatekeeper (Layer 1):** A lightweight, high-speed tracking and detection array running continuously at the edge to isolate vehicle bounding boxes and maintain tracking persistence.
2. **Targeted Micro-Networks (Layer 2):** Specialized classification modules that execute asynchronously *only* when specific vehicle classes or suspicious bounding boxes are identified by Layer 1.

By decoupling generic tracking from deep classification, the system reduces computational overhead on localized hardware, preserves system memory, and maintains continuous, real-time processing speeds.

---

## 2. Methodology

The implementation architecture is divided into four primary functional stages:

### A. Localized Edge Detection & Tracking
* **Detection:** An optimized **YOLOv10** architecture runs locally on edge nodes (e.g., NVIDIA Jetson platforms) to identify and classify core vehicle taxonomies (two-wheelers, auto-rickshaws, commercial vehicles, cars).
* **Tracking Persistence:** A **ByteTrack** engine utilizes Kalman Filter predictions to track vehicles across frames. This ensures that even when a vehicle is temporarily hidden behind a larger vehicle, its tracking identifier is preserved, preventing duplicate penalty tracking.

### B. Asynchronous Violation Analysis
* **Contextual Execution:** Instead of checking every frame for all possible traffic infractions, the framework uses conditional logic. Helmet compliance and multi-passenger (triple-riding) models run exclusively on bounding boxes flagged as two-wheelers.
* **Environmental Normalization:** Before inference occurs during poor weather or night cycles, frames are cleaned using **Zero-DCE (Zero-Reference Deep Curve Estimation)** for real-time low-light enhancement, paired with **Dark Channel Prior (DCP)** filtering to eliminate monsoon rain blur, dust haze, and headlight glare.

### C. Alphanumeric Extraction
* **Perspective Rectification:** When a violation is confirmed, **WPOD-NET** isolates the license plate and mathematically unwarps it into a flat, rectangular orientation, correcting for sharp or oblique camera angles.
* **Optical Character Recognition:** The normalized image is processed by a fine-tuned **PaddleOCR** engine trained on regional Indian registration typography to extract plate strings.

### D. Forensic Security & Compliance
* **Statutory Alignment:** To comply with **Section 65B of the Indian Evidence Act**, the system seals every violation bundle with a cryptographic hash.
* **Chain of Custody:** The edge node pulls a verified timestamp from **CERT-IN National Time Protocol (NTP)** servers, binds it to the image data, generates a **SHA-256 hash**, and encrypts the output via **AES-256** using an on-board Hardware Security Module (HSM). 
* **Privacy Controls:** An automated local anonymization routine permanently blurs the faces and plates of all non-violating commuters before data packaging.

---

## 3. System Assumptions

The structural validity of the HEAF framework relies on the following operational assumptions:

* **Hardware Capability:** Edge camera installations are equipped with minimal localized compute infrastructure equivalent to an NVIDIA Jetson Orin NX (or similar tensor-accelerated edge processing hardware).
* **Sensor Baseline:** Input video streams provide a minimum resolution of 1080p at 25 frames per second (FPS) to ensure structural clarity during plate unwarping routines.
* **Network Topology:** The edge nodes operate on an air-gapped local configuration, requiring external network bandwidth only when transmitting verified, encrypted violation metadata to central municipal servers.
* **Structural Stability:** The camera mounting infrastructure is structurally sound, experiencing only standard micro-vibrations or minor environmental drifts manageable by the automated calibration software.

---

## 4. Expected Evaluation Strategy

To validate HEAF without requiring an initial full-scale hardware deployment, the system's performance will be benchmarked using a multi-tiered evaluation strategy:

### A. Accuracy & Operational Metrics
The framework will be evaluated against standardized traffic datasets using three primary metrics:
* **Precision ($>98.5\%$ Target):** Ensuring that false positives are minimized to prevent erroneous penalties from being issued to compliant citizens.
* **Recall ($>92.0\%$ Target):** Ensuring comprehensive capture rates across dense, mixed traffic flows.
* **Latency ($<45\text{ms}$ Target):** Verifying that the processing pipeline completes a full detection and tracking cycle within real-time frame boundaries on edge hardware.

### B. Algorithmic Resilience Testing
* **Camera Drift Simulation:** Testing the **Dynamic Anchor Matching** system by introducing artificial coordinate shifts in the video stream to verify that the homography matrix updates and realigns the virtual stop-lines within 60 seconds.
* **Degradation Benchmarking:** Introducing synthetic rain distortion, fog overlays, and extreme low-contrast lighting profiles to evaluate the classification stability of the Zero-DCE and DCP preprocessing components.

### C. Tiered Validation Verification
Output pipelines will be verified using a confidence-score audit:
* **High-Confidence Tier ($\ge 85\%$):** Validating the automation accuracy of clean, direct matches.
* **Medium-Confidence Tier ($50\% - 84\%$):** Verifying that edge cases (such as obscured or mud-covered plates) are correctly isolated, encrypted, and routed to the Human-in-the-Loop (HITL) administrative verification dashboard.
