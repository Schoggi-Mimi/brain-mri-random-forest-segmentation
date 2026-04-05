# Brain MRI Tissue Segmentation with Random Forest Model Variants

This project evaluates multiple Random Forest strategies for voxel-wise brain tissue segmentation from T1- and T2-weighted MRI, using a shared medical image analysis pipeline and comparing whether one unified model is better than splitting labels across multiple models.

## Project overview
- Brain tissue segmentation from MRI using a classical medical image analysis pipeline
- Comparison of four classification strategies:
  - baseline multi-class Random Forest
  - per-label one-vs-rest Random Forest ensemble
  - grouped Random Forests for large vs small structures
  - hierarchical Random Forest with ROI refinement and auto-context
- Focus on small and difficult structures such as the hippocampus and amygdala
- Final project for the Medical Image Analysis Laboratory course at the University of Bern

## Repository structure
- `mialab/`: core pipeline modules for preprocessing, feature extraction, filtering, and utilities
- `experiments/`: implementations of the compared Random Forest strategies
- `pipeline.py`: main pipeline entry point
- `prepare_data.py`: data preparation utilities
- `plot_results.py`: result plotting and comparison scripts
- `reports/`: final report and presentation

## Data
- The project uses 3T brain MRI data from 30 Human Connectome Project subjects, with 20 used for training and 10 for testing. Each subject includes T1-weighted and T2-weighted volumes plus segmentation labels.
- The repository does **not** include the raw MRI dataset or atlas files

## Methods
- Atlas-based registration and skull stripping
- Intensity normalization on T1w and T2w images
- Voxel-wise feature extraction using spatial coordinates, intensities, and gradient magnitude
- Random Forest-based tissue classification
- Morphological post-processing
- Multi-seed evaluation and paired statistical testing across subjects
## Labels
The segmentation task includes:
- background
- white matter
- grey matter
- hippocampus
- amygdala
- thalamus

## Results
- The unified multi-class Random Forest was the most consistent overall under the studied setting.
- The per-label one-vs-rest ensemble performed worse on small structures such as the hippocampus and amygdala. For example, hippocampus Dice was 0.57 for the baseline versus 0.41 for the per-label model.
- Grouped and hierarchical variants were competitive but did not show consistent gains over the unified baseline.
- Evaluation included Dice as the primary metric, with Jaccard and Hausdorff distance reported as complementary measures.

## Reports
- `reports/final_report.pdf`: final written project report
- `reports/final_presentation.pdf`: final presentation slides

## How to run
```bash
pip install -r requirements.txt
python pipeline.py
python plot_results.py
```

## Notes on reproducibility
- This repository is a cleaned portfolio version of a university group project
- The project was based on a provided MIALab framework and extended with additional Random Forest experiments and comparative evaluation
- Raw dataset files are not redistributed in this repository

## Project context

Group project for the Medical Image Analysis Laboratory course, University of Bern.