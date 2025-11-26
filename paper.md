[comment]: # "required metadata section by JOSS"

---
title: '3W Toolkit: A Set of Tools for Oil & Gas Data Processing and Analysis'

tags:
  - Python
  - Oil and Gas
  - Data Processing
  - Signal processing
  
authors:
  - name: Sergio Lima Netto
    affiliation: "1"
    orcid:
  - name: Ricardo Vargas
    affiliation: "2"
    orcid:
    
affiliations:
-  index: 1
   name: Universidade Federal do Rio de Janeiro(UFRJ), Brazil

  - index: 2
    name: Petrobras, Brazil

date: 26 November 2025

bibliography: paper.bib

---

## Summary

The **3W Toolkit** is an open-source set of tools for time series processing, aimed at detecting and classifying faults in oil well operations. It features a modular architecture with blocks for data preprocessing, feature extraction, dimensionality reduction, model training, performance evaluation, and graphical outputs. The toolkit is designed for data scientists and engineers in the oil and gas industry who need fast and efficient tools to explore large volumes of data in production and exploration environments. This software is available as a Python package and includes clear documentation and example workflows for integration with existing systems.

It targets the automatic detection and classification of failure events during the practical operation of oil and gas wells and pipelines. The events currently being considered are part of the publicly available 3W dataset [1, 2] developed by Petrobras, the Brazilian oil holding company. The 3W dataset serves as a reference dataset for this project and is hosted on Figshare. However, the toolkit is not limited to the 3W dataset and can be adapted for other datasets as well.


## Software Description

The **3W Toolkit** is part of the **3W** project developed by UFRJ and Petrobras, aimed at providing tools for the processing and analysis of large volumes of data from oil and gas exploration and production operations. This set of tools includes functions for well data analysis, and fault detection.

The main motivation behind the **3W Toolkit** is the need for integrated, accessible tools for professionals in the oil and gas industry who face challenges in handling large quantities of data. Fault classification is performed using its modular framework, with an efficient system design, where one can choose from: several configurations of data pre-processing techniques, feature extraction, classifier algorithm, and desired performance metric.

The toolkit is developed in Python and can be easily integrated with other Python-based systems and data analysis workflows. Additionally, the **3W Toolkit** is open-source, allowing the community to contribute and collaborate on its improvement.

## Architecture


The **3W Toolkit** modularity facilitates constant system updates. Documentation allows for easier use by a wider community. A framework that is, to a certain extent, complete, incorporating various functionalities, encourages the use of this toolkit by a larger number of users. The schema shown in  illustrates the main classes of the toolkit.

To better understand how the system is organized, we can divide all classes into two main abstraction layers: _Application_ and _Core_.

The _Core_ layer contains all configuration (Config) classes. These classes define the parameters required by each functional module. In other words, they describe how each component should behave, specifying its inputs and parameters.

The _Application_ layer contains the operational classes, which implement the actual logic for interacting with datasets, preprocessing tools, feature extraction, models, evaluation, visualization, and pipelines.

![](diagrama_classes_Padilla.jpeg)

## Installation

Instructions on how to install the software.
```
git clone git@github.com:petrobras/3W.git
```

## Features

**3W Toolkit** offers a variety of features tailored to processing oil and gas data.

- Straightforward installation and usage
- Automated downloading and verification of the 3W Dataset
- Sensible data cleanup procedure
- Pre-processing steps included
- Feature Extraction modules included
- Data visualization tools
- Integration with Scikit-Learn for model training
- Pipeline for end-to-end model training
- Automated report generation (HTML or LaTeX)
- Customizable and extensible



## Example Usage

Here are a few examples of how to use **3W Toolkit** for common tasks in data processing and analysis:

### Examples

```python
# Download the latest version of the 3W Dataset
from ThreeWToolkit.dataset import ParquetDataset, ParquetDatasetConfig

config = ParquetDatasetConfig(path="./dataset")
dataset = ParquetDataset(config)

# Data preparation
from ThreeWToolkit.dataset import ParquetDataset, ParquetDatasetConfig

config = ParquetDatasetConfig(path="./dataset")
dataset = ParquetDataset(config)

# Employs the Multi-Layer Perceptron (MLP) model 
from .models.mlp import MLP


```
