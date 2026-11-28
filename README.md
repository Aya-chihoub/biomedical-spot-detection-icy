# Biomedical Spot Detection with Icy

Biomedical image analysis practical (M2 VMI) using **Icy** to detect and count bright spots in fluorescence images.

## Objectives

- **Part A — `Tracking_FITC.tif`**: Compare Wavelet Spot Detector with Triangle thresholding and Connected Components over 168 frames.
- **Part B — simulated images**: Pending release of the images by the instructor.
- **Part C — `Some cells.jpg`**: Segment blue nuclear regions, detect green spots and quantify ROI inclusion.

## Results

| Analysis | Result |
| --- | ---: |
| Wavelet, frame 0 (scale 2, sensitivity 100) | 118 spots |
| Triangle, frame 0 (minimum size 2 px) | 290 components |
| Wavelet, 168 frames | 34,295 exported detections |
| Triangle, 168 frames | Batch ran; complete per-frame export unavailable |
| Segmented nuclear ROIs | 20 |
| Green spots (Wavelet scale 2, sensitivity 80) | 1,379 |
| Spots included in nuclear ROIs | 532 |
| Mean / sample SD of included spots per ROI | 26.60 / 15.67 |

## Methods

**Part A:** An Icy `Sequence frame batch` loops through the fluorescence sequence. One detection method uses Wavelet Spot Detector; the other applies an automatic Triangle threshold followed by binary segmentation, Connected Components (minimum size 2 px), and component counting.

**Part C:** The blue channel (ch 2) is thresholded with Otsu (threshold 45) and connected components are filtered (minimum size 10 px) to obtain 20 nuclear ROIs. The green channel (ch 1) is analyzed by Wavelet Spot Detector (scale 2, sensitivity 80). ROI Inclusion Analysis counts spots enclosed in the nuclear ROIs.

## Reproduction

Open the image data in **Icy**, extract the green and blue channels for Part C, load the `.protocol` workflows in Protocols Editor, and select the correct image inputs. The Part C inclusion step retrieves **previously generated ROIs**, so it is not fully self-contained.

## Limitations

- Segmented blue structures are **nuclei**, not complete cell boundaries.
- The Triangle batch processes all 168 frames, but its Excel export in this setup saves the last frame, not all per-frame counts.
- A larger detection count does not establish accuracy without ground truth.
- Part B is pending because the simulated images have not yet been provided.

## Data availability

The full `Tracking_FITC.tif` (~281 MB) and instructor-provided microscopy data are **not committed**. Redistribution permission should be checked before publishing them.

This repository documents a course practical performed in **Icy**, not Python-based image detection.
