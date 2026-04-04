Shreyas Wani 
PRN 25070123131
EXPERIMENT 11
The provided notebook, EXP11.ipynb, documents a structured approach to Exploratory Data Analysis (EDA) by processing both a custom-built student dataset and a standard automotive dataset. The initial phase of the code focuses on manual data construction, where a Python dictionary is converted into a pandas DataFrame containing attributes like Roll Number, Gender, Department, and CGPA. This section emphasizes data persistence by exporting the created records into a students.csv file and immediately verifying the integrity of the data through structural attributes. By checking the shape and size of the DataFrame, the code ensures that all five student records and their corresponding four attributes are correctly loaded and ready for analysis.

Once the data structure is verified, the script transition into statistical validation and metadata inspection to understand the distribution of the values. Using built-in diagnostic tools, the code reveals that the average CGPA among the students is 8.06, with a performance range spanning from 6.8 to 9.1. Technical summaries provide a high-level view of the memory usage and data types, ensuring that numerical values like CGPA are recognized as floats while categorical data like Department are handled as objects. This step is vital for identifying the "health" of the dataset before applying more complex analytical filters or visualizations.

The final segment of the analysis scales up to a larger real-world scenario by importing the Cars93.csv dataset, which consists of 93 distinct car models. The code performs rigorous quality checks to identify missing information, uncovering significant gaps such as 34 null entries in the AirBags column and 11 in Luggage.room. By utilizing sampling and unique value counts, the script explores the diversity of the automotive market, highlighting variations across 32 different manufacturers. This comprehensive workflow demonstrates how to effectively clean, inspect, and summarize data to derive meaningful insights from both small-scale and large-scale datasets.

Gemini said
The provided notebook, EXP11.ipynb, documents a structured approach to Exploratory Data Analysis (EDA) by processing both a custom-built student dataset and a standard automotive dataset. The initial phase of the code focuses on manual data construction, where a Python dictionary is converted into a pandas DataFrame containing attributes like Roll Number, Gender, Department, and CGPA. This section emphasizes data persistence by exporting the created records into a students.csv file and immediately verifying the integrity of the data through structural attributes. By checking the shape and size of the DataFrame, the code ensures that all five student records and their corresponding four attributes are correctly loaded and ready for analysis.

Once the data structure is verified, the script transition into statistical validation and metadata inspection to understand the distribution of the values. Using built-in diagnostic tools, the code reveals that the average CGPA among the students is 8.06, with a performance range spanning from 6.8 to 9.1. Technical summaries provide a high-level view of the memory usage and data types, ensuring that numerical values like CGPA are recognized as floats while categorical data like Department are handled as objects. This step is vital for identifying the "health" of the dataset before applying more complex analytical filters or visualizations.

The final segment of the analysis scales up to a larger real-world scenario by importing the Cars93.csv dataset, which consists of 93 distinct car models. The code performs rigorous quality checks to identify missing information, uncovering significant gaps such as 34 null entries in the AirBags column and 11 in Luggage.room. By utilizing sampling and unique value counts, the script explores the diversity of the automotive market, highlighting variations across 32 different manufacturers. This comprehensive workflow demonstrates how to effectively clean, inspect, and summarize data to derive meaningful insights from both small-scale and large-scale datasets.

Summary of Functions and Purposes
Function	Purpose
pd.DataFrame(data)	     Converts a Python dictionary or list into a structured table (DataFrame) for analysis.
df.to_csv()	             Saves the current DataFrame into a CSV file for external storage or future use.
df.shape	               Returns a tuple representing the dimensionality (rows, columns) of the dataset.
df.size	                 Calculates the total number of elements (cells) in the entire DataFrame.
df.info()	               Displays a technical summary including data types, non-null counts, and memory usage.
df.describe()	           Generates descriptive statistics like mean, standard deviation, min, max, and quartiles.
pd.read_csv()	            Imports data from an external CSV file into a pandas DataFrame.
df.head() / df.tail()	    Retrieves the first or last 5 rows of the dataset to provide a quick visual preview.
df.sample(n)	            Returns a random selection of n rows to observe data variety and avoid bias.
df.isnull().sum()	        Detects and counts missing (null) values in every column of the dataset.
df.duplicated().sum()	    Identifies and counts the number of identical rows to ensure data uniqueness.
df.nunique()	            Counts the number of unique entries in each column to understand data diversity.

