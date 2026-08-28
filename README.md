# 🌍 Terrorism Hotspots Analysis :
This project is an EDA of the Global Terrorism Database (GTD) in which I answered some questions and extracted insights regarding the patterns in terrorism attacks. I tried to use the best of what I learned in data science as well as my best analytical skills.

# 🛠️ Technologies and Skills :
1. Python.
2. Jupyter.
3. Pandas.
4. NumPy.
5. Folium.
6. Matplotlib and Seaborn.
7. Statistics and Analysis (outlier detection, exploration ...)
8. Data Cleaning.
9. Git and GitHub.

# 📊 Dataset : 
The dataset used for this project is an extract from the Global Terrorism Database (GTD) - an open-source database including information on terrorist attacks around the world from 1970 through 2017. Here is the link for the dataset: [https://www.kaggle.com/datasets/START-UMD/gtd](https://www.kaggle.com/datasets/START-UMD/gtd)

The dataset contains information like :
- Incident's full date.
- Incident's full location.
- Incident's success status.
- Whether the incident is suicidal or not.
- Number of perpetrators.
- Number of casualties.
- Attack type and target type.
- Weapon type.
- Group name.

# 📈 Approach :
- Loading the dataset and having a basic understanding of its components.
- Data cleaning and preparation.
- Univariate analysis.
- Relation between some features.
- Answering questions.

# 📌 Key Insights :
- The number of terrorism attacks increased sharply from 2014 to 2016, especially in the Middle East and South Asia.
- There is a strong correlation between the number of casualties and the total number of incidents per year, but there are also some individual incidents with very high numbers of casualties that affect this correlation (outliers).
- The most common methods of attack are bombing and armed assaults, with some irregularities such as the dominance of assassination from 1972 to 1973.
- The most active regions are the Middle East, South Asia, and South America.
- The majority of attacks succeed and are not suicidal.
- The targets are generally private citizens and properties, followed by military and police, then government and businessmen.
- Countries with high activity generally have a high number of terrorist groups, but there are some other countries with lower activity but higher variety of groups (like countries in Western Europe).
- There is a positive correlation between the size of the group and the success rate of the attack.

# 📁 Project Structure :
```text
dataset
Terrorism_Hotspots_Analysis.ipynb
maps/
README.md
requirements.txt
```
# 🚀 Getting Started :
1. Clone the repository.

```bash
git clone https://github.com/ParsaDEV15/TerrorismHotspot.git
```

2. Install the required packages.

```bash
pip install -r requirements.txt
```
3. download the dataset from the link mentioned above and place it in the dataset folder .
4. Open the notebook and run the analysis.

