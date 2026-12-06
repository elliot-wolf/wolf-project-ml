# Boston 311 Service Requests: Does the City Meet its Deadlines?
- Elliot Wolf
- CS6140
- Project aims to predict whether a Boston 311 service request will be fulfilled by its deadline based on 5 main features.

# Reproducibility
In order to replicate results, the only notebook needed is wolf-modeling.ipynb. wolf-preprocessing.ipynb was used to pull data from Analyze Boston's API (https://data.boston.gov/dataset/311-service-requests) and clean the data, resulting in the dataset boston311_clean.csv.gz. This is the only dataset needed for result reproduction, and it is included in the data folder. Run wolf-modeling.ipynb from the main repo folder. Required packages can be installed using: `pip install -r requirements.txt`.

# Repo Structure
```
wolf-project-ml/
├── data/
│   └── boston311_clean.csv.gz   # Cleaned dataset created by wolf-preprocessing.ipynb
├── .gitignore
├── README.md
├── requirements.txt             
├── wolf-preprocessing.ipynb   # Pulls data from Analyze Boston API, cleans data for analysis
└── wolf-modeling.ipynb        # Models 3 classifiers
```

# Required Packages
- pandas, numpy, scikit-learn, torch


# Data Source
https://data.boston.gov/dataset/311-service-requests
