# A Dual-Pipeline Hybrid Architecture for Non-Invasive Blind Navigation

Research artifacts for the paper by Otieno Dorn Dickence, *A Dual-Pipeline Hybrid
Architecture for Non-Invasive Blind Navigation: Balancing Metric Depth Vision,
Low-Resolution tFUS Physics, and Silent Wearable Feedback* (December 2026).

The repository is arranged around the paper's reproducible artifacts. It contains
the analysis notebook, the reported Stage 1/1.1 and Stage 2 metrics, and figures.
The paper PDF and manuscript source are not included.

## Repository contents

| Path | Paper content |
| --- | --- |
| `blindresearch.ipynb` | Vision depth-grid analysis and k-Wave tFUS simulation |
| `data/videos/blindtestvid.mp4` | Indoor clip supplied for the Stage 1/1.1 analyses |
| `data/stage1_metrics.csv` | Stage 1 CPU relative-depth frame metrics |
| `data/stage1_1_metrics.csv` | Stage 1.1 GPU metric-depth frame metrics |
| `data/stage2_tfus_metrics.csv` | Stage 2 steering, transmission, and focal-width metrics |
| `figures/stage1_analysis.png` | Stage 1 analysis figure |
| `figures/stage1_1_analysis.png` | Stage 1.1 analysis figure |
| `figures/stage2_tfus_maps.png` | Stage 2 simulated pressure maps |
| `figures/esppic.PNG` | Stage 3 ESP32/3x3 LED-proxy screenshot |

## Reproducing the analyses

Open `blindresearch.ipynb` from the repository root in Jupyter or Colab. The
Stage 1 and Stage 1.1 video-processing cells use
`data/videos/blindtestvid.mp4`. Stage 1.1 requires a CUDA-capable GPU and
downloads the Hugging Face metric-depth model. The Stage 2 section requires
`k-wave-python` and its supported simulation backend. Running the notebook
generates the corresponding CSVs under `data/` and the Stage 2 map under
`figures/`.

The committed CSVs and figures are the artifacts reported in the paper. Fresh
execution may produce different timings depending on the runtime and hardware.

## Paper/repository alignment

- The paper describes an ESP32 UDP receiver and a Wokwi simulation named
  `blindproj`. The screenshot below is included, but the firmware and Wokwi
  project/source are not currently in this repository.
- The proposed Stage 4 human-factors trial is a protocol, not a completed study;
  no participant data are included.
- The paper's code-and-data availability statement should be updated if these
  missing artifacts are not added to the public release.
- The tFUS results are simulation results. Pressure transmission and focal
  width alone do not establish tissue temperature or human safety; keep safety
  language within the evidence unless a validated thermal analysis is added.

## Publication cross-checks

- The Stage 1 CPU mean of 5,893.55 ms matches all 240 rows; excluding frame 0
  gives 5,893.65 ms. Align the number and “post-warmup” label in the paper.
- The Stage 1.1 any-cell alert count is 181/240 for 3x3 and 182/240 for 5x5.
  Identify which grid the paper's 181/240 figure represents.
- The PDF's references [4] and [5] appear to need fuller bibliographic details.
  Verify author names, venue, year, pages, and DOI or stable URL before submission.
- Report the source-video provenance/license and exact runtime/model versions,
  even if the video itself cannot be redistributed.
- Confirm the clip may be shared publicly and that any people, voices, or
  identifying details in it are cleared for release.

![ESP32 and 3x3 LED proxy in the Wokwi simulation](figures/esppic.PNG)

## License

See [`LICENSE`](LICENSE).
