# CareCompass

![CareCompass Logo](assets/logo.png)

[Live Demo](https://4rbgpmzor5fhteg5la9fdh.streamlit.app/classifier)

A comprehensive tool designed to analyze and predict student well-being based on health, stress levels, and depression indicators using machine learning models.

### Key Highlights
*   ⚡ **Data-Driven**: Trained on multiple student well-being datasets.
*   📊 **Actionable**: Generates custom PDF reports for users.
*   🧠 **Transparent**: Uses SHAP for model interpretability, explaining model decisions.

---

## Status Badges
![Tests](https://img.shields.io/badge/tests-passing-brightgreen)
![License](https://img.shields.io/badge/license-MIT-blue.svg)
![Python](https://img.shields.io/badge/python-3.13-blue.svg?style=flat&logo=python)

## Workflow Architecture
```text
Data Sources (CSV) -> trainAll.py -> Models (.pkl) -> streamlit_app.py -> User Dashboard/PDF
```

## Disclaimer
> **Note:** CareCompass is for educational and illustrative purposes only. It is not a diagnostic tool and should not replace professional mental health advice.

## Demonstration
### App Run-through
- [Watch on YouTube](https://youtu.be/Vo4VthQy5Kc?si=sfi0DVYcfjL2QttS)

### Hackathon Demo
- [Watch on YouTube](https://youtu.be/lJcFMofJ1Ug?si=wzlKTZL6Nb8FDT9w)

### Dashboards & Reports
- **Form Dashboard**: ![CareCompass Form Dashboard](readme/dashboard1.png)
- **Result Dashboard**: ![CareCompass Result Dashboard](readme/dashboard2.png)
- **Report PDF**: ![CareCompass Report PDF](readme/pdf.png)

More demonstration images are available [here](demo/README.md).

## Why we made CareCompass
Student depression, health issues, and stress are major factors affecting many students worldwide. CareCompass aims to mitigate this widespread issue and increase awareness by using machine learning to identify students at risk of depression, health issues, or stress.

## Note
This project was submitted to the FRONTIER//26 hackathon. The write-up for the project can be found [here](hackathon_materials/WRITE_UP.md). The DevPost submission of CareCompass can be found [here](https://devpost.com/software/carecompass-7m4ulx).

## Features
- **Health Analysis**: Predicts student health status.
- **Stress Monitoring**: Monitors and assesses student stress levels.
- **Depression Assessment**: Evaluates potential depression indicators.
- **Interactive Dashboard**: Built with [Streamlit](https://streamlit.io/) for easy visualization and interaction.

## Tech Stack & Dependencies
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat&logo=streamlit&logoColor=white)
![Scikit-Learn](https://img.shields.io/badge/scikit_learn-F7931E?style=flat&logo=scikit-learn&logoColor=white)
![Pandas](https://img.shields.io/badge/pandas-150458?style=flat&logo=pandas&logoColor=white)
![Joblib](https://img.shields.io/badge/joblib-blue?style=flat&logo=python&logoColor=white)
![SHAP](https://img.shields.io/badge/SHAP-purple?style=flat)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat&logo=numpy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-ffffff?style=flat&logo=matplotlib&logoColor=black)
![Pytest](https://img.shields.io/badge/Pytest-0A9EDC?style=flat&logo=pytest&logoColor=white)
![Imbalanced-Learn](https://img.shields.io/badge/Imbalanced--Learn-blue?style=flat&logo=python)

## Data Sources
The models are trained on:
1. [Student Health Data](https://www.kaggle.com/datasets/ziya07/student-health-data)
2. [Student Stress Monitoring](https://www.kaggle.com/datasets/mdsultanulislamovi/student-stress-monitoring-datasets)
3. [Depression Student Dataset](https://www.kaggle.com/datasets/ikynahidwin/depression-student-dataset)

## Model Performance

| Model | Metric | Mean Value (+/- Std) |
| :--- | :--- | :--- |
| **health.pkl** | Accuracy | 0.751 (+/- 0.027) |
| | Recall Macro | 0.749 (+/- 0.033) |
| | Precision Macro | 0.772 (+/- 0.042) |
| | F1 Macro | 0.709 (+/- 0.038) |
| | ROC AUC OvR | 0.833 (+/- 0.007) |
| | Neg Log Loss | -0.744 (+/- 0.013) |
| | Avg Precision Score Macro | 0.721 (+/- 0.018) |
| **stress.pkl** | Accuracy | 0.885 (+/- 0.023) |
| | Recall Macro | 0.886 (+/- 0.023) |
| | Precision Macro | 0.886 (+/- 0.022) |
| | F1 Macro | 0.885 (+/- 0.023) |
| | ROC AUC OvR | 0.985 (+/- 0.004) |
| | Neg Log Loss | -0.256 (+/- 0.023) |
| | Avg Precision Score Macro | 0.974 (+/- 0.007) |
| **depression.pkl** | Accuracy | 0.898 (+/- 0.047) |
| | Recall | 0.919 (+/- 0.052) |
| | Precision | 0.885 (+/- 0.041) |
| | F1 | 0.901 (+/- 0.042) |
| | ROC AUC OvR | 0.967 (+/- 0.024) |
| | Neg Log Loss | -0.261 (+/- 0.069) |
| | Avg Precision Score | 0.971 (+/- 0.018) |

## Directory Overview
This project is structured to separate data, modeling, and application logic.

```text
careCompass/
├── .github/                # CI/CD and repository settings
├── charts/                 # Visualizations generated for analysis
├── demo/                   # Demonstration materials and media
├── hackathon_materials/    # Project documentation and write-ups
├── models/                 # Serialized machine learning models (.pkl files)
├── pages/                  # Additional Streamlit pages for the app
├── readme/                 # Images and assets for the README.md
├── compare.py              # Script to compare model performance
├── depression.py           # Logic for depression assessment model
├── health.py               # Logic for health analysis model
├── inspectData.py          # Utilities for dataset inspection
├── requirements.txt        # Python project dependencies
├── streamlit_app.py        # Main entry point for the Streamlit dashboard
├── stress.py               # Logic for stress monitoring model
├── trainAll.py             # Script to train and save all models
└── utils.py                # Shared utility functions and helpers
```

## How to Run
1. Clone the repository.
2. Install the dependencies: `pip install -r requirements.txt`
3. Train all models: `python trainAll.py`
4. Run the Streamlit App: `python -m streamlit run streamlit_app.py`

## Testing
CareCompass uses `pytest`. To run all unit tests:
```bash
python -m pytest -v 
```

## License
This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
