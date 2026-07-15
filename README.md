# SDG-Bogor

## A Data Science Framework for Assessing Village Development and Sustainable Development Goals

[![Dataset](https://img.shields.io/badge/Dataset-Bogor__SDG.xlsx-green)](Bogor_SDG.xlsx)
[![Jupyter Notebook](https://img.shields.io/badge/Notebook-Bogor__analysis.ipynb-orange?logo=jupyter)](Bogor_analysis.ipynb)
[![Open in Google Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/taiduydinh/sdg-bogor/blob/main/Bogor_analysis.ipynb)

This repository contains the dataset and Jupyter Notebook associated with the study:

> **A Data Science Framework for Assessing Village Development and Sustainable Development Goals: A Case Study from West Java, Indonesia**

The study proposes a sector-oriented data science framework for assessing village development and Sustainable Development Goal (SDG)-related conditions using Village Potential Statistics (PODES; *Potensi Desa*) data from Bogor, West Java, Indonesia.

## Overview

Reliable village-level information is important for monitoring development and supporting the Sustainable Development Goals. However, complete SDG indicator data and a single global village development index are not always available at the local level.

This project uses PODES variables as practical proxy indicators for assessing village-level development and SDG-related conditions. Rather than constructing one overall index, the analysis defines sector-specific classification and regression tasks using policy-relevant target variables.

The analytical framework includes:

- data cleaning and variable harmonization;
- mixed numerical and categorical data preprocessing;
- exploratory data analysis;
- target screening and selection;
- sector-wise and cross-sector feature selection;
- classification and regression modeling;
- comparative model evaluation; and
- visualization of village development patterns.

## Repository Contents

| File | Description |
|---|---|
| [`Bogor_SDG.xlsx`](Bogor_SDG.xlsx) | Curated village-level dataset used in the study |
| [`Bogor_analysis.ipynb`](Bogor_analysis.ipynb) | Jupyter Notebook containing the data analysis and machine-learning workflow |
| `README.md` | Project description, usage instructions, and citation information |

## Dataset

The dataset contains observations from **503 villages** in Bogor, West Java, Indonesia.

It contains **188 variables**:

- **6 regional and administrative identifier variables**; and
- **182 development-related variables** organized into eight sectors.

The identifier variables describe:

1. province;
2. subdistrict code;
3. subdistrict name;
4. village code;
5. village name; and
6. district status.

### Sector composition

| Sector | Number of variables | Numeric-like | Categorical-like |
|---|---:|---:|---:|
| Economics | 8 | 3 | 5 |
| Government service | 47 | 15 | 32 |
| Health and education | 9 | 3 | 6 |
| Infrastructure | 25 | 4 | 21 |
| Natural disaster and environment | 48 | 35 | 13 |
| Security | 4 | 1 | 3 |
| Transportation and accessibility | 5 | 0 | 5 |
| Village service and assets | 36 | 20 | 16 |
| **Total** | **182** | **81** | **101** |

The variables describe village conditions related to economic activity, public services, health and education, infrastructure, environmental risk, natural disasters, security, transportation, accessibility, village administration, and public assets.

The dataset contains mixed numerical and categorical variables. A value of `0` is not automatically treated as missing because its meaning depends on the coding definition of each variable. For some variables, `0` is a valid category; for others, it represents an undefined or not-applicable condition.

## Relationship to the Sustainable Development Goals

The eight sectors are most closely related to the following Sustainable Development Goals:

- **SDG 3:** Good Health and Well-Being
- **SDG 4:** Quality Education
- **SDG 8:** Decent Work and Economic Growth
- **SDG 9:** Industry, Innovation and Infrastructure
- **SDG 11:** Sustainable Cities and Communities
- **SDG 13:** Climate Action
- **SDG 15:** Life on Land
- **SDG 16:** Peace, Justice and Strong Institutions

The dataset is not a complete official Village SDG survey. Instead, PODES variables that conceptually overlap with Village SDG questionnaire dimensions are used as proxy indicators for village-level SDG-related assessment.

## Sector-Specific Learning Tasks

Since the dataset does not contain a single global Village Development Index, the study formulates separate classification and regression tasks for each sector.

| Sector | Classification target | Regression target | Retained predictors |
|---|---|---|---:|
| Economics | `cat_R403A` | `num_R1207K2` | 5 |
| Government service | `cat_R807A` | `num_R809D` | 23 |
| Health and education | `cat_R704AC` | `num_R704AS` | 7 |
| Infrastructure | `cat_I19` | `num_I18` | 23 |
| Natural disaster and environment | `cat_R604E` | `num_R602` | 28 |
| Security | `cat_R1306C2` | Not retained | 2 |
| Transportation and accessibility | `cat_R1001C1` | Not retained | 3 |
| Village service and assets | `cat_R1401A` | `num_R1602` | 34 |

### Classification targets

The classification tasks represent categorical village conditions such as:

- main economic sector;
- public-service facility status;
- access to health facilities;
- cellular signal quality;
- disaster-mitigation construction availability;
- ease of access to the nearest police post;
- public transportation availability; and
- village information-system status.

### Regression targets

The retained regression tasks represent numerical village conditions such as:

- number of economic facilities and infrastructure;
- number of farmer groups;
- number of health facilities;
- number of BTS towers;
- number of people affected by natural disasters; and
- number of village government officials.

Regression tasks were not retained for the Security and Transportation and accessibility sectors because suitable numerical target variables were not available after exploratory screening.

## Analysis Workflow

The notebook implements the following workflow:

1. Load the PODES-based village dataset.
2. identify administrative, numerical, and categorical variables.
3. Harmonize variable types and category definitions.
4. Process missing, undefined, and not-applicable values.
5. Organize variables into the eight development sectors.
6. Examine numerical-variable distributions.
7. Examine categorical-variable proportions and class imbalance.
8. Screen candidate classification and regression targets.
9. Select sector-wise and cross-sector predictors.
10. Train multiple classification and regression models.
11. Compare model performance across sectors.
12. Visualize model results and village development patterns.

## Evaluation

Classification performance is evaluated using **accuracy**.

Regression performance is evaluated using the **coefficient of determination**, \(R^2\).

The study compares multiple machine-learning models because no single model is expected to perform best across all development sectors.

## Main Findings

The experimental results show that predictive performance differs considerably across sectors.

- Classification performance is generally moderate to strong.
- Classification tasks are generally more stable than regression tasks.
- No single classification model performs best in every sector.
- All six retained regression sectors obtain positive \(R^2\) values.
- The strongest regression results are obtained in:
  - health and education;
  - natural disaster and environment; and
  - infrastructure.
- Economics and government service are comparatively more difficult to predict.
- Flexible nonlinear, boosting, nearest-neighbor, and ensemble tree models are competitive in several regression tasks.
- Feature-selection strategies should be selected according to the characteristics of each sector.

The findings support sector-oriented analysis rather than the use of one uniform model or one overall village development target.

## Running the Notebook

### Option 1: Google Colab

Open the notebook directly in Google Colab:

[![Open in Google Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/taiduydinh/sdg-bogor/blob/main/Bogor_analysis.ipynb)

### Option 2: Run locally

Clone the repository:

```bash
git clone https://github.com/taiduydinh/sdg-bogor.git
cd sdg-bogor
```

Install Jupyter and the main data-science packages:

```bash
pip install jupyter pandas numpy scipy scikit-learn matplotlib seaborn openpyxl
```

Start Jupyter Notebook:

```bash
jupyter notebook
```

Open `Bogor_analysis.ipynb` and run the cells in order.

The following files should remain in the same directory:

```text
Bogor_SDG.xlsx
Bogor_analysis.ipynb
```

## Data Sources

The dataset was compiled from Village Potential Statistics, known as PODES (*Potensi Desa*), produced by BPS-Statistics Indonesia.

- **Village Potential Statistics of Indonesia:**  
  https://www.bps.go.id/en/publication/2022/03/24/ceab4ec9f942b1a4fdf4cd08/village-potential-statistics-of-indonesia.html

- **Village SDGs project description:**  
  https://sdgs.ub.ac.id/inacol-sdgs/18-goals-kemendes/

Users should acknowledge BPS-Statistics Indonesia as the original source of the PODES data.

## Limitations

The project has several limitations:

- A complete direct Village SDG survey was not available for all villages in Bogor.
- PODES variables are therefore used as proxy indicators for SDG-related village conditions.
- The analysis uses cross-sectional data.
- The selected target variable differs across sectors.
- The targets should not be interpreted as one overall SDG score or one global Village Development Index.
- The identified relationships are predictive associations and should not be interpreted as causal effects.

## Future Work

Future work will extend this project by:

- incorporating richer SDG-aligned village data;
- incorporating spatial and temporal information;
- applying mixed-type clustering to identify groups of villages with similar development profiles;
- examining the geographic distribution of village clusters;
- applying additional explainable machine-learning techniques; and
- developing decision-support tools for village-level development monitoring and policy support.

## Authors

- **Tharuka Herath**
- **Nafisa Pratiwi**
- **Tai Dinh**
- **Deri Siswara**
- **Arielle Ariane Nacar**
- **Nayomi Vandergert**
- **Indahwati**
- **Anwar Fitrianto**
- **Wuyi Yue**

## Affiliations

1. **The Kyoto College of Graduate Studies for Informatics**, Kyoto, Japan
2. **Department of Statistics and Data Science, Faculty of Mathematics and Natural Sciences, IPB University**, Bogor, Indonesia


## Contact

**Tai Dinh**  
Corresponding author

- Email: [t_dinh@kcg.ac.jp](mailto:t_dinh@kcg.ac.jp)
- ORCID: https://orcid.org/0000-0001-7597-4262

## Citation

When using the dataset, notebook, or analytical framework, please cite the associated paper:

```bibtex
@unpublished{herath2026data,
  author = {
    Herath, Tharuka and
    Pratiwi, Nafisa and
    Dinh, Tai and
    Siswara, Deri and
    Nacar, Arielle Ariane and
    Vandergert, Nayomi and
    Indahwati and
    Fitrianto, Anwar and
    Yue, Wuyi
  },
  title = {
    A Data Science Framework for Assessing Village Development
    and Sustainable Development Goals:
    A Case Study from West Java, Indonesia
  },
  year = {2026},
  note = {Camera-ready manuscript},
  url = {https://github.com/taiduydinh/sdg-bogor}
}
```

To cite this repository directly, use:

```bibtex
@misc{sdgbogor2026,
  author = {
    Herath, Tharuka and
    Pratiwi, Nafisa and
    Dinh, Tai and
    Siswara, Deri and
    Nacar, Arielle Ariane and
    Vandergert, Nayomi and
    Indahwati and
    Fitrianto, Anwar and
    Yue, Wuyi
  },
  title = {
    SDG-Bogor:
    Dataset and Notebook for Village Development
    and Sustainable Development Goals Assessment
  },
  year = {2026},
  publisher = {GitHub},
  howpublished = {\url{https://github.com/taiduydinh/sdg-bogor}},
  url = {https://github.com/taiduydinh/sdg-bogor}
}
```

## Data and Code Use

This repository is provided for academic research and educational purposes.

The curated dataset is derived from PODES data produced by BPS-Statistics Indonesia. Users are responsible for complying with the terms and attribution requirements of the original data provider.

Unless a separate license is added to this repository, permission for redistribution, modification, or commercial use should be requested from the corresponding author.
