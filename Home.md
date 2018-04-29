Welcome to the namsor-powerbi-connector wiki!

# Getting Started with Using NamSor Gender API
Names can be genderized either one-by-one, or by pages of a few hundred names. 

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

**Check Gender Result** : check your query result (gender inferrence is not 100% accurate, only very accurate in many cases)
[[https://github.com/namsor/namsor-powerbi-connector/blob/master/img/5_Check_NamSorGender_API_Result.png|alt=Check gender result]]

**Query (right click) > Create Function** : create a gender **Function** from the qender **Query**. 
[[https://github.com/namsor/namsor-powerbi-connector/blob/master/img/6_CreateFunctionFromQuery.png|alt=Check gender result]]

**Function (right click) > Edit Function** : edit the gender **Function** so it takes two text parameters, the firstName and lastName. You can default the geographic country (ISO2 code) to your data context (ex. United States = us), or create a third parameter which will take the geographic context from your data.
[[https://github.com/namsor/namsor-powerbi-connector/blob/master/img/7_EditFunctionParameters.png|alt=Check gender result]]

**Function (right click) > Edit Function** : edit the gender **Function** so it takes two text parameters, the firstName and lastName. You can default the geographic country (ISO2 code) to your data context (ex. United States = us), or create a third parameter which will take the geographic context from your data.
[[https://github.com/namsor/namsor-powerbi-connector/blob/master/img/7_EditFunctionParameters.png|alt=Check gender result]]









