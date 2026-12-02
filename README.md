# MPHY0058 Group Coursework — Group 3

Heart-rate estimation from an optical sensor recording and a smartphone video using Python and the Fast Fourier Transform (FFT).

This project addresses the two coursework tasks:

- **Part A:** plot the optical sensor signal against time and automatically estimate its heart rate.
- **Part B:** extract and plot the mean greyscale value of each video frame against time, then automatically estimate the heart rate.

The notebook also evaluates the FFT estimator using synthetic signals with known heart rates and compares the effects of a Hann window and zero padding.

Repository: https://github.com/MarilynBao/MPHY0058CourseworkG3

## Project structure

Expected local structure after adding the supplied video:

```text
MPHY0058CourseworkG3/
├── README.md
├── .gitignore
├── notebooks/
│   └── heart_rate_analysis.ipynb
├── data/
│   ├── heart_beat_signal.csv
│   └── video_of_finger.MOV
├── figures/
├── outputs/
└── report/
    └── MPHY0058report-3.docx
```

- `notebooks/`: analysis code, explanations, plots and validation.
- `data/`: input recordings.
- `figures/`: generated plots and example video frames.
- `outputs/`: processed signals, heart-rate estimates and validation results in CSV format.
- `report/`: methods, justification of processing choices, results, discussion and references.

## Input data

Both recordings were supplied for the coursework.

| File | Description |
| --- | --- |
| `heart_beat_signal.csv` | Optical sensor recording with two columns and no header: time in seconds and signal amplitude. |
| `video_of_finger.MOV` | Fingertip video used to extract a mean greyscale signal. |

The CSV is included in the repository. The MOV file is excluded from Git because of its size. Obtain the video from the coursework materials on Moodle and place it in `data/` using the exact filename shown above.

## Requirements

The notebook was verified with:

| Component | Version |
| --- | --- |
| Python | 3.13.9 |
| NumPy | 2.3.5 |
| pandas | 2.3.3 |
| Matplotlib | 3.10.6 |
| OpenCV (`cv2`) | 5.1.0 |

For execution in VS Code, use the Python and Jupyter extensions.

Install the required packages in the Python environment that will be selected as the notebook kernel:

```bash
python -m pip install numpy pandas matplotlib opencv-python ipykernel
```

## How to run

1. Clone or download the repository.
2. Place both input files in `data/`.
3. Open the project folder in VS Code.
4. Open `notebooks/heart_rate_analysis.ipynb`.
5. Select the Python kernel containing the required packages.
6. Restart the kernel, then run all cells from top to bottom.

The notebook supports a working directory of either the project root or `notebooks/`.

Running all cells creates `figures/` and `outputs/` if needed and regenerates the analysis files. Existing generated files with the same names are overwritten.

## Expected results

Results rounded to two decimal places:

| Recording | Original FFT | Refined FFT: Hann window + zero padding |
| --- | --- | --- |
| Optical sensor | 55.15 BPM | 55.64 BPM |
| Smartphone video | 71.87 BPM | 71.51 BPM |

The video analysis reads 1,852 frames at approximately 29.978 frames per second.

The original video estimate remains 71.87 BPM across all 13 tested processing settings.

## Generated outputs

Key output files include:

| File in `outputs/` | Contents |
| --- | --- |
| `csv_signal_clean.csv` | Optical sensor signal after baseline removal. |
| `heart_rate_result.csv` | Original optical sensor heart-rate estimate and FFT bin spacing. |
| `video_mean_gray.csv` | Mean greyscale value of each video frame and its time. |
| `video_signal_processed.csv` | Raw, detrended and filtered video signals. |
| `video_heart_rate_result.csv` | Original video heart-rate estimate and processing settings. |
| `video_robustness_parameters.csv` | Results for the tested preprocessing settings. |
| `video_robustness_windows.csv` | Original FFT estimates from overlapping video windows. |
| `validation_summary.csv` | Synthetic validation errors grouped by recording length. |
| `validation_ablation.csv` | Comparison of windowing and zero-padding variants. |
| `validation_video_windows.csv` | Original and refined estimates across video windows. |

Plots are saved as PNG files in `figures/`.

## Interpretation and limitations

Reference heart rates were not provided for the real recordings, so their estimation errors cannot be measured directly. Synthetic validation describes performance under the simulated conditions and does not establish accuracy on the real recordings.

Zero padding provides a finer frequency grid for peak selection; it does not improve the underlying frequency resolution set by the recording duration. Noise, motion artefacts and harmonics can still affect peak selection.

Further methodological details and limitations are discussed in the report.

## Team

| Name | GitHub username |
| --- | --- |
| Jessie Bai | abcdefzvesvh |
| Keyu Zhou | keyuzhou0725 |
| Zirui Wang | Zwang77 |
| Marilyn Bao | MarilynBao |
| Yuyao Li | Lydiaaa666888 |

Contribution percentages are stated in the report, and development history is recorded in the repository commits.