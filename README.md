# Nanopore-Epigenomics-NGS-Pipeline
nanopore-epigenomics-ngs-pipeline/ │ ├── README.md ├── data/ │   └── sample_metadata.csv ├── scripts/ │   ├── qc_pipeline.sh │   ├── alignment_minimap2.sh │   ├── methylation_analysis.sh │ ├── results/ │   ├── fastqc_reports.png │   ├── alignment_stats.png │   ├── methylation_profile.png │ └── report/     └── nanopore_epigenomics_report.pdf
# Nanopore-Based Epigenomic Analysis Pipeline (DNA Methylation)

## Overview
This project focuses on analyzing nanopore sequencing data to identify DNA methylation patterns for epigenetic biomarker discovery.

An end-to-end pipeline was developed for data acquisition, quality control, alignment, and methylation analysis using long-read sequencing data.

## Objectives
- Process nanopore sequencing data
- Perform quality control and preprocessing
- Align reads to reference genome
- Detect DNA methylation patterns
- Identify potential epigenetic biomarkers

## Workflow

1. Data Acquisition
   - Downloaded sequencing data from ENA/SRA

2. Quality Control
   - FastQC used to assess read quality

3. Alignment
   - Minimap2 used for long-read alignment

4. Methylation Analysis
   - Nanopolish / equivalent tools used to detect methylation

5. Visualization
   - Generated methylation profiles and QC plots

## Tools & Technologies
- FastQC (quality control)
- Minimap2 (long-read alignment)
- Nanopolish (methylation analysis – ongoing)
- Python & Bash scripting
- NGS data processing workflows

## Partial Results
- Successfully processed nanopore sequencing datasets
- Generated quality control reports using FastQC
- Performed long-read alignment using Minimap2
- Established a functional pipeline for epigenomic analysis
- Initial methylation analysis is underway

## Project Status
🚧 Ongoing

Pipeline development and optimization are complete. Advanced analysis and biological interpretation are in progress.

## Author
Pavani Annambhotla
