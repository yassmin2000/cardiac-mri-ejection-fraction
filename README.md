# Ejection fraction from cardiac MRI

Course project for RADDI 514, University of Alberta (Fall 2025).

Ejection fraction is the share of blood the left ventricle pumps out with each beat. This project estimates it from short-axis cine MRI: segment the left ventricle, turn the masks into volumes, find the fullest and emptiest frames, and compute

$$\mathrm{EF} = \frac{V_{ED} - V_{ES}}{V_{ED}} \times 100$$

where $V_{ED}$ is the volume at end-diastole (fullest) and $V_{ES}$ the volume at end-systole (emptiest).

It compares a classical segmentation method with a deep learning one. The [report](report/report.pdf) has the details.

## Contents

```
notebooks/ef_pipeline.ipynb     segmentation, volumes, ED/ES frames and ejection fraction
notebooks/unet_variants.ipynb   comparison of network variants
report/                         report (PDF and LaTeX source)
```

## Run

The notebooks are written for Google Colab with a GPU.

1. Download the [ACDC dataset](https://www.creatis.insa-lyon.fr/Challenge/acdc/).
2. Put it in your Google Drive as `MyDrive/acdc/Training` and `MyDrive/acdc/Testing`, one folder per patient.
3. Open `ef_pipeline.ipynb` in Colab and run the cells in order. The training cell must run before the evaluation cells.

`unet_variants.ipynb` uses the RADDI 514 Assignment 3 images in `MyDrive/lv_deeplearning`, which are not included.

To run outside Colab, install `requirements.txt`, remove the `google.colab` lines and change the Drive paths.

## Scope

The notebook works on the two annotated frames that ACDC provides for each patient, and decides which is end-diastole and which is end-systole from their volumes. It does not yet process the full cine series.

This is coursework, not a clinical tool.

## Data

ACDC is licensed CC BY-NC-SA 4.0 for non-commercial research and is not redistributed here. Please cite:

> O. Bernard, A. Lalande, C. Zotti, F. Cervenansky, et al. "Deep Learning Techniques for Automatic MRI Cardiac Multi-structures Segmentation and Diagnosis: Is the Problem Solved?" *IEEE Transactions on Medical Imaging*, 37(11), 2514–2525, 2018. doi: [10.1109/TMI.2018.2837502](https://doi.org/10.1109/TMI.2018.2837502)
