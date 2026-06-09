# FAIMDL Road Scene Semantic and Anomaly Segmentation Project

This repository contains the final implementation and results for the **FAIMDL Image Segmentation and Anomaly Segmentation Project**.

The project evaluates semantic segmentation and anomaly segmentation models for road-scene understanding. It compares professor-provided EoMT checkpoints, fine-tunes a COCO-trained EoMT model on Cityscapes, evaluates ERFNet pixel-based anomaly baselines, and evaluates EoMT mask-based anomaly baselines with temperature scaling.

## Project Pipeline

The final notebook implements four main stages.

### Step 4: EoMT semantic segmentation comparison

Two professor-provided EoMT checkpoints are evaluated:

* EoMT-Cityscapes
* EoMT-COCO

The Cityscapes-trained checkpoint is evaluated directly on Cityscapes validation data. The COCO-trained checkpoint is mapped to the Cityscapes label space for comparison.

### Step 5: Fine-tuning COCO EoMT on Cityscapes

The COCO-trained EoMT checkpoint is adapted to Cityscapes using three fine-tuning strategies:

* class-head only fine-tuning
* class-head + mask-head fine-tuning
* LoRA fine-tuning

The final fine-tuned model is the LoRA checkpoint trained for 3 epochs.

### Step 7: ERFNet pixel-based anomaly baselines

ERFNet is evaluated as a conventional pixel-based anomaly segmentation baseline using:

* MSP
* MaxLogit
* MaxEntropy

### Step 8: EoMT mask-based anomaly baselines

EoMT models are evaluated as mask-based anomaly segmentation models using:

* MSP
* MaxLogit
* MaxEntropy
* RbA
* MSP temperature scaling

The final anomaly segmentation configuration is:

**EoMT-FineTuned-LoRA + MSP(best temperature by AuPRC)**

## Final Results

The final semantic segmentation comparison produced the following key results.

| Model                    | Semantic mIoU |
| ------------------------ | ------------: |
| EoMT-COCO                |        49.09% |
| EoMT-FineTuned-ClassMask |        66.14% |
| EoMT-FineTuned-LoRA      |        67.83% |
| EoMT-Cityscapes          |        81.68% |

The final anomaly segmentation comparison showed that **EoMT-FineTuned-LoRA + MSP(best temperature by AuPRC)** improved over the ERFNet MaxLogit baseline on all evaluated anomaly datasets.

| Dataset      | ERFNet MaxLogit AuPRC | Final EoMT-LoRA AuPRC |   Gain |
| ------------ | --------------------: | --------------------: | -----: |
| SMIYC RA-21  |                 36.93 |                 69.43 | +32.50 |
| SMIYC RO-21  |                  2.77 |                 70.17 | +67.40 |
| FS L&F       |                  3.27 |                  9.01 |  +5.74 |
| FS Static    |                  6.44 |                 35.84 | +29.40 |
| Road Anomaly |                 14.28 |                 72.94 | +58.66 |

## Repository Structure

```text
notebooks/
  FAIMDL_Final_Master_READY_fully_runned.ipynb

results/
  FAIMDL_final_steps4_5_7_8_results.xlsx
  FAIMDL_final_metadata.json
  tables/
  report_tables/
  figures/

docs/
  project_documentation.md

configs/
  run_config_example.json
```

## External Data and Result References

Large datasets, model checkpoints, and full experiment outputs are not stored directly in this GitHub repository because they exceed normal repository size limits. They are provided through Google Drive folders.

### CourseProjectAnomaly folder

This folder contains the main course project assets, including professor-provided checkpoints and anomaly validation data.

Google Drive link:

```text
https://drive.google.com/drive/folders/15kxc_8s6kdL4lqRobjgTGjhR-uwD1NDk?usp=sharing
```

Expected important files inside this folder:

```text
eomt_cityscapes.bin
eomt_coco.bin
Anomaly_Validation_Datasets.zip
```

### Project_Results folder

This folder contains generated experiment outputs from the final full run, including checkpoints, CSV tables, Excel workbooks, figures, metadata files, and report-ready comparison results.

Google Drive link:

```text
https://drive.google.com/drive/folders/1gsPvnbIWZ7HiYrIGU41SyMqgg69jy2SP?usp=sharing
```

Expected important folders inside this Drive folder:

```text
final_master_steps4_5_7_8/
step5_finetune_coco_eomt/
step7_erfnet_pixel_baselines/
step8_eomt_mask_based_baselines/
```

The most important final result file is:

```text
Project_Results/final_master_steps4_5_7_8/FAIMDL_final_steps4_5_7_8_results.xlsx
```

The final metadata file is:

```text
Project_Results/final_master_steps4_5_7_8/FAIMDL_final_metadata.json
```

## Google Colab Paths

The notebook expects the folders to be mounted in Google Colab under:

```text
/content/drive/MyDrive/CourseProjectAnomaly
/content/drive/MyDrive/Project_Results
```

If the folders are copied to another Google Drive account, the internal paths in the notebook should be updated accordingly.

## Data and Checkpoints

Large files are not included in this repository. This includes:

* Cityscapes dataset files
* anomaly validation dataset archives
* professor-provided EoMT checkpoint files
* trained `.pth`, `.bin`, `.pt`, or `.ckpt` checkpoint files

The notebook expects these files to be available in Google Drive paths configured inside the notebook.

Main expected checkpoint paths:

```text
/content/drive/MyDrive/CourseProjectAnomaly/eomt_cityscapes.bin
/content/drive/MyDrive/CourseProjectAnomaly/eomt_coco.bin
/content/drive/MyDrive/Project_Results/step5_finetune_coco_eomt/checkpoints/step5_lora_epoch_3_SAFE.pth
```

## Metrics

The project uses the following metrics:

* **mIoU** for semantic segmentation
* **AuPRC** for anomaly segmentation
* **FPR95** for anomaly segmentation

Higher mIoU and AuPRC are better. Lower FPR95 is better.

## Anomaly Mask Interpretation

Anomaly masks are interpreted as:

```text
anomaly = mask > 0 and mask != 255
valid pixels = mask != 255
```

The ignore value is 255.

## Reproducibility Notes

The final run was executed in Google Colab with GPU acceleration. To avoid RAM crashes during high-resolution anomaly evaluation, valid pixels were subsampled using:

```text
MAX_PIXELS_PER_IMAGE = 50000
```

The same random seed was used for reproducibility.

## Main Output Files

The most important final output files are:

```text
results/FAIMDL_final_steps4_5_7_8_results.xlsx
results/tables/final_anomaly_comparison.csv
results/report_tables/report_erfnet_vs_eomt_lora_improvement.csv
results/figures/report_auprc_gain_over_erfnet.png
```

## Conclusion

The final results show that LoRA fine-tuning improves the adaptation of COCO-trained EoMT to Cityscapes. The final mask-based anomaly segmentation pipeline, **EoMT-FineTuned-LoRA + MSP(best temperature by AuPRC)**, provides the strongest overall anomaly segmentation performance compared with the ERFNet pixel-based baseline.