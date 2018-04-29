Names can be genderized either one-by-one, or by pages of a few hundred names. 

## Using Gender Batch API (calling the API by pages of a few hundred names)
First, we create a simple **Query** using **Get Data > Online Services > Gender API** which returns a single value ('male', 'female' or 'unknown'). Then, we create a **Function** from this **Query**. Last, we **Invoke Custom Function** to create a new column 'gender' in our table, based on the columns that contain first and last names. Let's do this step-by-step.

