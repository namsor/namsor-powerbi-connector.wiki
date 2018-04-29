Welcome to the namsor-powerbi-connector wiki!

# Getting Started with Using NamSor Gender API
Names can be genderized either one-by-one, or by pages of a few hundred names. 

## Using Gender API (calling the API one name at a time)
First, we create a simple **Query** using **Get Data > Online Services > Gender API** which returns a single value ('male', 'female' or 'unknown'). Then, we create a **Function** from this **Query**. Last, we **Invoke Custom Function** to create a new column 'gender' in our table, based on the columns that contain first and last names. 

[[https://github.com/namsor/namsor-powerbi-connector/blob/master/img/0_createTable.png|alt=Create Table]]




