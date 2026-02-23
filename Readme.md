# Titanic project
This is my starting project to learn datascience and modelling through Kaggles challenge on [Titanic survival problem](https://www.kaggle.com/competitions/titanic)
## Steps to start
1. [Install Anaconda](https://www.anaconda.com/download-success) - a tool to run the Jupyter notebook
2. Jupyter notebook can be used to develop run the data science AI projects.

On Anaconda navigator, select Environment -> Base (root) -> open terminal. Use the command `conda init cmd.exe`. This will intilialize anaconda on the windows command prompt.

## Create a datascince environment 
Refer this [YouTube video](https://www.youtube.com/watch?v=hVcEv7rEN24)
### Step 1 - Creation of environment
1. Basic command to create a worksspace environment
```conda create --name <NAME_OF_ENV> python=<PYTHON_VERSION>```
```
conda create --name datascience python=3.13
```
2. The above command will install different dependant modules for our environment

3. The use the command `conda activate <ENV_NAME>` in our case`conda activate datascience`. This will activate our enviornment.

4. Important libraries

- numpy - multi dimensional arrays, linear algebra, `pip install numpy`

- matplotlib- visualization library
`pip install matplotlib`

- pandas - datastructure dataframe to work with tables, xl sheets, etc.
`pip install pandas`

- scikit-learn

- seaborn

all of them can be downloaded in a signle command also

```pip install scikit-learn seaborn```

### Step-2 Integration with pycharm

Please note this is paid one (30 day trial). Better opt out for something different like vs code or Jupyter notebooks
Skip this if you are going to use Jupyter
[Install Pycharm](https://www.jetbrains.com/pycharm/data-science/?var=anaconda) form Jetbranins either thorugh anaconda navigator or directly form the jetbranins website.

Install notebook (Jupyter)
```conda install notebook```

### Open form Jupyter notebook

```jupyter notebook```
### Starting the project

1. Click File -> new notebook
2. Import the dependancies. 
```
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
```
#### Data set notes

**Variable Notes**

**pclass:** A proxy for socio-economic status (SES)
- 1st = Upper
- 2nd = Middle
- 3rd = Lower

**age:** Age is fractional if less than 1. If the age is estimated, is it in the form of xx.5

**sibsp:** The dataset defines family relations in this way...
- Sibling = brother, sister, stepbrother, stepsister
- Spouse = husband, wife (mistresses and fiancés were ignored)

**parch:** The dataset defines family relations in this way...
- Parent = mother, father
- Child = daughter, son, stepdaughter, stepson
Some children travelled only with a nanny, therefore parch=0 for them.