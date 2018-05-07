Welcome to the namsor-powerbi-connector wiki!

# Getting Started with Using NamSor Gender API
Names can be genderized either one-by-one, or by pages of a few hundred names. This connector **doesn't require an API Key** : you can enter a dummy and it will work. However, for large volumes we recommend using [PowerBI-Gender-Batch-API-Connector](https://github.com/namsor/namsor-powerbi-connector/wiki/PowerBI-Gender-Batch-API-Connector), which requires an API Key and processes hundreds of names at a time.

## Using Gender API (calling the API one name at a time)
First, we create a simple **Query** using **Get Data > Online Services > Gender API** which returns a single value ('male', 'female' or 'unknown'). Then, we create a **Function** from this **Query**. Last, we **Invoke Custom Function** to create a new column 'gender' in our table, based on the columns that contain first and last names. Let's do this step-by-step.

**Enter Data** : Let's start with a basic table, with two names. It could be anything that has names (an Excel file, an other API request).
[[https://github.com/namsor/namsor-powerbi-connector/blob/master/img/0_createTable.png|alt=Create Table]]

**Get Data > More > Online Services > NamSor Gender API** : after installing the NamSor PowerBI Connector, your should see a list of data sources
[[https://github.com/namsor/namsor-powerbi-connector/blob/master/img/1_getData_NamSorGenderAPI.png|alt=Get Data NamSor Gender API]]

**Enter Credentials** : enter your NamSor API Key, something like _namsor.com/john.smith@company.com/123456_ 
[[https://github.com/namsor/namsor-powerbi-connector/blob/master/img/2_enterCredentials_NamSor_APIKey.png|alt=NamSor API Key]]

**Edit Parameters** : ignore the error (due to null default values) and edit parameters for the connector
[[https://github.com/namsor/namsor-powerbi-connector/blob/master/img/3_ignoreError_EditParameters.png|alt=Edit Parameters]]

**Enter Parameters** : enter your parameters (ex. John Smith, us)
[[https://github.com/namsor/namsor-powerbi-connector/blob/master/img/4_NamSorGender_API_EditParameters.png|alt=Enter Parameters]]

**Check Gender Result** : check your query result (gender inferrence is not 100% accurate, only very accurate in many cases)
[[https://github.com/namsor/namsor-powerbi-connector/blob/master/img/5_Check_NamSorGender_API_Result.png|alt=Check gender result]]

**Query (right click) > Create Function** : create a gender **Function** from the qender **Query**. 
[[https://github.com/namsor/namsor-powerbi-connector/blob/master/img/6_CreateFunctionFromQuery.png|alt=Create Function]]

**Function (right click) > Edit Function** : edit the gender **Function** so it takes two text parameters, the firstName and lastName. You can default the geographic country (ISO2 code) to your data context (ex. United States = us), or create a third parameter which will take the geographic context from your data.
[[https://github.com/namsor/namsor-powerbi-connector/blob/master/img/7_EditFunctionParameters.png|alt=Edit Function]]

**Invoke Function** : invoke the gender **Function** with some parameters, ex. John Smith. If that works, then you're almost ready to append gender to your data file.
[[https://github.com/namsor/namsor-powerbi-connector/blob/master/img/8_TestGenderFunction.png|alt=Test Function]]


**Add Column > Invoque Custom Function** : invoke the gender **Function** to add a column to your table, selecting which columns contain the first and last names
[[https://github.com/namsor/namsor-powerbi-connector/blob/master/img/9_AddColumnFromFunction.png|alt=Invoque Custom Function]]

**View Results** : the added column should contain the inferred gender. You can now use this data in your report and dashboards.
[[https://github.com/namsor/namsor-powerbi-connector/blob/master/img/10_CheckColumnResults.png|alt=View Gender Results]]

**Example** : this is an example of dashboard.
[[https://github.com/namsor/namsor-powerbi-connector/blob/master/img/2017_GenderGap_in_MandA_v1.png|alt=Gender Gap in M&A]]






