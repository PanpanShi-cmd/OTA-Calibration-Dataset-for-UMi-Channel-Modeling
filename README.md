# OTA Calibration Dataset for UMi Channel Modeling

## Overview

This repository provides research data supporting over-the-air (OTA) calibration and antenna characterization for ultra-massive MIMO (UM-MIMO) channel modeling in a 15-GHz urban microcell (UMi) scenario. The dataset consists of the **anechoic-chamber MIMO geometry** and **selected antenna radiation patterns** used in the associated research.

## Dataset Contents

### 1. Anechoic-Chamber MIMO Geometry

**File:** [`Chamber_MIMO_Geometry.mat`](Chamber_MIMO_Geometry.mat)

The MATLAB file describes the geometric configuration of the **128-element Tx array** and the **16-element Rx array** in the anechoic chamber. It contains the following variables:

| Variable | Size / type | Description |
|---|---|---|
| `TXch` | 128 × 3 | Three-dimensional coordinates (X, Y, Z) of the 128 Tx elements, in meters. |
| `RXch` | 16 × 3 | Three-dimensional coordinates (X, Y, Z) of the 16 Rx elements, in meters. |
| `Gch` | MATLAB structure | Geometric information for all 128 × 16 = 2,048 Tx–Rx links, including link distances, global and local propagation directions, and angles for antenna-pattern lookup. |
| `R_Tx_ch` | 3 × 3 | Rotation matrix describing the Tx array orientation (local-to-global). |
| `R_Rx_ch` | 3 × 3 | Rotation matrix describing the Rx array orientation (local-to-global). |
| `angleStep_deg` | Scalar | Angular step (0.1°) used for rounding the local geometry angles. |
| `patternAngleConvention` | Text | Angular convention used for radiation-pattern lookup (`cst_signed_native`). |

The geometry corresponds to the specific UMi chamber configuration. The Rx array consists of two rows of eight elements, with Rx 1–8 in the upper row and Rx 9–16 in the lower row, numbered from left to right within each row in the array front view.

Each link-wise field in `Gch` is a 128 × 16 matrix, indexed by Tx element (row) and Rx element (column). The structure also contains two 3 × 3 rotation matrices, `Gch.R_Tx` and `Gch.R_Rx`. For example, `Gch.distance(p,q)` is the propagation distance in meters between Tx element `p` and Rx element `q`. The departure direction is defined from Tx to Rx; the Rx look direction is defined from Rx to Tx. The pattern-angle fields (`txThetaPattern`, `txPhiPattern`, `rxThetaPattern`, and `rxPhiPattern`) follow the CST native signed-Theta convention.

The Rx array is translated by 5.32 m along the global X-axis relative to its original coordinates in the chamber configuration. This offset should not be interpreted as the exact distance of every Tx–Rx link; the individual distances are provided in `Gch.distance`.

### 2. Selected Antenna Radiation Patterns

The repository provides radiation-pattern data for selected Tx/Rx antenna elements at 15 GHz and two reference distances:

| Parameter | Released data |
|---|---|
| Tx elements | 1 (selected from 128 elements) |
| Rx elements | 1 (selected from 16 elements) |
| Frequency | 15.000 GHz |
| Reference distances | 5.32 and 1,000 m |
| Pattern configurations | Finite-distance (5.32 m) and far-field (1,000 m reference) |
| File format | TXT |

The four radiation-pattern files are provided in the root directory:

| Antenna element | Reference distance | File |
|---|---|---|
| Tx 1 | 5.32 m | [`Tx_element_1_5.32m_15_GHz.txt`](Tx_element_1_5.32m_15_GHz.txt) |
| Tx 1 | 1,000 m (far-field) | [`Tx_element_1_1000m_15_GHz_farfield.txt`](Tx_element_1_1000m_15_GHz_farfield.txt) |
| Rx 1 | 5.32 m | [`Rx_element_1_5.32m_15_GHz.txt`](Rx_element_1_5.32m_15_GHz.txt) |
| Rx 1 | 1,000 m (far-field) | [`Rx_element_1_1000m_15_GHz_farfield.txt`](Rx_element_1_1000m_15_GHz_farfield.txt) |

**These files are a representative subset of antenna radiation patterns, not a complete pattern database for every element, frequency, and distance.** The 1,000 m files are designated as far-field references. The reference distances describe the pattern configurations and do not represent additional chamber geometries. The `angleStep_deg` value in the geometry file describes geometry-angle processing; it does not specify the angular sampling interval or measurement accuracy of the released TXT patterns.

## Scope

The repository provides the chamber geometry and a selection of antenna-pattern data for the associated UMi study. It does not contain the complete outdoor channel-measurement dataset, the outdoor array geometry, the full antenna-pattern database, or a full implementation of the calibration and channel-processing workflow.

## Citation

If you use this dataset in your research or publications, please cite this repository using the citation information provided in [`CITATION.cff`](CITATION.cff). A BibTeX entry for LaTeX is also available in [`CITATION.bib`](CITATION.bib).

**Dataset:** OTA Calibration Dataset for UMi Channel Modeling

**Repository:** https://github.com/PanpanShi-cmd/OTA-Calibration-Dataset-for-UMi-Channel-Modeling
