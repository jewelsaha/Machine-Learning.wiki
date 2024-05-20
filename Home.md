Welcome to the Machine-Learning wiki!
You will find all the resources (codes, datasets and slides)  of our Machine Learning A-Z course right here:
https://www.superdatascience.com/pages/machine-learning

Section 2.8:  
> Matchine Learning Process has 3 main steps : 
1. Data Pre-Processing : 
	- Import the data, 
        - Clean the data, 
        - Split into training & test sets 	

2. Modelling : 
        - Build the model 
	- Train the model
	- Make predictions
	
3. Evaluations : 
        - Calculate performance metrics
        - Make a verdict on our model (Whether its a good fitting data)


Section 2.10:
> Feature Scaling :
Always applied to columns, not also cross column.

![Feature scaling](https://github.com/jewelsaha/Machine-Learning/assets/37889218/db254373-316a-4e6d-85ad-58ba4b179616)

 
Mainly 2 types of Feature Scaling
1. Normalization: 

X' = X - Xmin / Xmax - Xmin
[0~1]

Example: 
Person Blue -   70000$ - 45 Years
Person Purple - 60000$ - 44 Years
Person Red    - 52000$ - 40 Years
Here question is which of 2 person is more similiar to purple person?  

Now Salary diff can be important or may be year gap is important. How to logically determined which one is closer?

applying the Normalization, It becomes : 

Person Blue     1       - 1 Years
Person Purple - 0.444 - 0.8 Years
Person Red    - 0 -       0 Years
Now we can say Purple is closer to Blue. 


2. Standardisation: 
X' = X - miu(Avg) / sigma(Standard Deviation)	
[-3 ~ +3]

____________________________________________

Section 3.12 : Data Pre-processing in Python 
- Import Libraries 
- Import Dataset
- Taking care of missing data 
- Encode categorical data 
      - Independent Variable >> Predictors 
	  - Dependent Variable >> What u want to predict 
- Split the datasets into the training set and test set. 
- Feature Scaling 

Section 3.14
- We need Pandas here for importing csv file
- output of a certain function by pandas which will be used to read all the values of the csv dataset (certain format of data > we call it Dataframe which will create same row and column)
- read all the values of the csv dataset by Pandas >> read_csv('Data.csv') > this will create data frame.

- Now on pre-processing part, we'll need 2 more variable, like X and Y for following definition : 

Important Principle in ML : 
In any Data Frame: 2 Entity ~
1. Feature : those column, by which you will define Dependent Variable (Usually norm is first column)
2. Dependent Variable Vector : That you want to predict based on feature (Usually norm is last column )
For Example : a data frame is as below 
Country - Age - Salary - Purchased car 
Based on the above data title, Country - Age - Salary are Feature and as based on their data, we determine car purchasing column, so Dependent variable vector is Purchased car column.

#importing the libraries
import numpy as np
import matplotlib.pyplot as plt
import pandas as pd

#importing the dataset 
dataset = pd.read_csv(Data.csv)
x = dataset.iloc[:, :-1].values #iloc means locate indexes of the column & row, [:] means all the rows, [:, :-1] means, all rows and all column except the last column
y = 
