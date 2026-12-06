# Meter-Review – Automated Utility Meter Verification & OCR Assistant

A high-throughput desktop automation and computer-vision assistant built in **Python** to streamline the daily auditing of **2,000–7,000+ utility meter readings**.

## Key Features
- **Hybrid Computer Vision & OCR:** Combines **OpenCV** image preprocessing (denoising, thresholding, contrast enhancement) with **Tesseract OCR** to extract and validate meter readings.
- **Parallel Processing:** Uses Python `multiprocessing` to process large image batches smoothly without UI lag.
- **Smart Anomaly Detection:** Automatically flags abnormal consumption spikes, blurry images, or mismatched entries.
- **Workflow Acceleration:** Keyboard-driven review and GUI automation (`PyAutoGUI`) to meet strict daily deadlines.

**Tech Stack:** Python 3 • OpenCV • Tesseract OCR • Multiprocessing • PyAutoGUI • CustomTkinter
