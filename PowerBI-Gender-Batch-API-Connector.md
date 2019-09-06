Names can be genderized either one-by-one, or by pages of a few hundred names. NOTE: on 9th June 2019, we've updated the connector to use NamSor API v2. From that version onward, your source table should have a column with a unique identifier. If you don't have one, PowerBI can create a unique ID for you from "Add Column > Index Column".

## Using Gender Batch API (calling the API by pages of a few hundred names)
First, we process our entire table with NamSor Gender Batch API connector, which returns a new table with the original names and gender information. Then, we create a new column in both tables that contain the concatenated names : it will be used to link the original table (without gender information) to the gender table.

**Enter Data** : Let's start with a basic table, with two names. It could be anything that has names (an Excel file, an other API request).
[[https://github.com/namsor/namsor-powerbi-connector/blob/master/img/0_createTable.png|alt=Create Table]]

**Get Data > More > Online Services > NamSor Gender Batch API** : after installing the NamSor PowerBI Connector, your should see a list of data sources
[[https://github.com/namsor/namsor-powerbi-connector/blob/master/img/1b_getData_NamSorGenderBatchAPI.png|alt=Get Data NamSor Gender Batch API]]

**Enter Credentials** : enter your NamSor API Key, something like _namsor.com/john.smith@company.com/123456_ 
[[https://github.com/namsor/namsor-powerbi-connector/blob/master/img/2_enterCredentials_NamSor_APIKey.png|alt=NamSor API Key]]

**Edit Parameters** : ignore the error (due to null default values) and edit parameters for the connector
[[https://github.com/namsor/namsor-powerbi-connector/blob/master/img/3_ignoreError_EditParameters.png|alt=Edit Parameters]]

**Enter Parameters** : select your table and enter the names of the columns that contain the firstName and the lastName
[[https://github.com/namsor/namsor-powerbi-connector/blob/master/img/4b_NamSorGenderBatch_API_EditParameters.png|alt=Enter Parameters]]

**Check Gender Result** : your query result should be a new table, with a row for each unique name in your original table
[[https://github.com/namsor/namsor-powerbi-connector/blob/master/img/5b_Check_NamSorGenderBatch_API_Result.png|alt=Check gender result]]

**Example** : this is an example of dashboard.
[[https://github.com/namsor/namsor-powerbi-connector/blob/master/img/2017_GenderGap_in_MandA_v1.png|alt=Gender Gap in M&A]]
