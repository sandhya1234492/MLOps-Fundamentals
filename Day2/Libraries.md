what is numPy?
numpy stands for numerical Python.
it is a pyhton library used for numerical and mathematical operations.
widely used in:
  -data science
  -machine learning
  -data analytics
  -scientific computing
it supports fast operationd on large collections of numbers.
its main data structure is called an Array (ndarray).  

important Array properties
print(a.ndim)
print(a.shape)
print(a.size)
print(a.dtype)

what is pandas?
it is a python library built on top of NumPy.
widely used in:
   data science 
   machine learning

the name comes from panel data. 
used to import ,display,manipulate and export data
think of pandas as microsoft excel inside python

      series                dataframe
1D (one dimensional)      2D 
single column of data     rows and columns
has labels(index)         has row and column labels


display complete DataFrame: 
print(df.to_string())

function       purpose
df.head()      first 5 rows
df.head(10)    first 10 rows
df.tail()        last rows
df.sample(5)   random 5 rows
df.columns     columns name 
df.shape       no.of rows and columns
df.info()      dataset information


Matplotlib and seaborn
matplotlib is a python used to create visualizations such as:
line charts
bar charts
histograms

functiond:
plt.plot(): creates a line chart
plt.title(): adds chart title
plt.xlabel(): adds X-axis label
plt.ylabel(): adds Y-axis label
plt.show(): displays the chart

Seaborn
Seaborn is a python data visualization library built on top of Matplotlib

why do we use seaborn?
to visualize relationships between features
to understand data distribution
to identify outliers