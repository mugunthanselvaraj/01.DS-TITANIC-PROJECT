# Titanic project
This is my starting project to learn datascience and machine learning modelling through Kaggles challenge on [Titanic survival problem](https://www.kaggle.com/competitions/titanic)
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

### Step-2 Integration with pycharm (for free tools use jupyter notebook)

Please note this is paid one (30 day trial). Better opt out for something different like vs code or Jupyter notebooks.
Skip this if you are going to use Jupyter
[Install Pycharm](https://www.jetbrains.com/pycharm/data-science/?var=anaconda) form Jetbranins either thorugh anaconda navigator or directly form the jetbranins website.

Install notebook (Jupyter)
```conda install notebook```

### Open form Jupyter notebook
To open the jupyter notebok use the below command and go to browser.
```jupyter notebook```

## Step-3 Continue on jupyter notebook
Now continue with `TITANIC_WORK.ipynb` what is provided in the project which will guide how to analyse the provided train data, clean the data and build a appropriate model with this data and finally to test with the given test data.

## Step-4

- Go to [Titanic competition](https://www.kaggle.com/competitions/titanic) and click 'Submit Prediction' button.
- Upload the 'preditions.csv' file which was generated from our python project (jupyter notebook).
- You can get any public score which is decent enough if it is above `0.7`!
