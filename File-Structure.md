## File structure of the project
### database_utils.py
This module contains the ```DatabaseConnector``` class, which contains the necessary methods for reading credentials, connecting to Amazon RDS and uploading to PostgreSQL. I have also included an ```upload_all()``` method that will upload all of the currently specified DataFrames together, as well as a ```run_sql_alteration_script()``` method that accesses the relevant attached plain text document to run an SQL query to adjust the database as required once it has been imported.

```ask_for_credentials()``` Calls the three methods that ask the user for credentials; 

```ask_for_db_creds()```

```ask_for_postgres_creds()``` 

```ask_for_aws_creds()```

This automatically creates the relevant `YAML` files in the directory enabling the class to connect to the data sources. 


```read_db_creds(file_path)``` Takes the file path to the RDS credentials as an argument and reads them into a dictionary. This is used in the ```init_db_engine()``` and the ```connect_to_sql_db()``` methods.

```init_db_engine()``` Takes the dictionary output from 'read_db_creds' and initialises a database engine in order to connect with Amazon RDS.

```list_db_tables()``` Takes the 'db_engine' output from 'init_db_engine' and returns a list of available Amazon RDS tables to extract from.

```connect_to_sql_db()``` Called within the upload_to_db() method, takes the provided PostgreSQL credentials and creates an engine to connect.

```upload_to_db(dataframe, table_name)``` Takes a DataFrame and desired table name as arguments, and uploads the DataFrame to an SQL database, defined by credentials stored in a YAML file, a message will print to confirm that the table has either been correctly uploaded, or that there has been an error

```upload_all(de_instance)``` Takes an instance of DataExtractor as an argument and asks for user input to determine whether to use default or custom table  names when uploading to the database.

```run_sql_alteration_script()``` Runs an SQL query stored in the working directory, which formats the column types of the SQL database and creates the star-based schema.
        


### data_extraction.py
This contains the ```DataExtractor``` class, which is comprised of several methods capable of retrieving data from the following formats:

- Amazon RDS database
- PDF document
- API endpoint
- Amazon S3
- json

All of the given input information required to retrieve the data has been used to set the class attributes:

![image](https://github.com/user-attachments/assets/09670c6d-2373-41f7-8776-e51b87e24cfd)

The ```extract_all()``` method then calls each relevant method within the class and passes these attributes as respective arguments to download all of the data from each of the different sources. 

``` read_rds_table(table_name, dbc)```:

Takes a table name and an instance of the DatabaseConnector class as arguments and returns the relevant table from Amazon RDS as a Pandas DataFrame.

```retrieve_pdf_data(link)```:

Takes a PDF link as an argument and returns the information as a Pandas DataFrame.

```list_number_of_stores(no_of_stores_endpoint, headers_dictionary)```:

Takes an API endpoint and headers dictionary as arguments and returns the number of available records

```retrieve_stores_data(endpoint, headers)```:

Takes an API endpoint and headers dictionary as arguments, returning a Pandas DataFrame containing the information from the API.

```extract_from_s3(address)```:

Takes an Amazon S3 address as an argument and casts the information into a Pandas DataFrame



#### data_cleaning.py
The ```data_cleaning``` module contains the ```DataCleaning``` class, which holds a variety of separate methods for cleaning all of the data retrieved from the various sources.

```clean_all(de_instance)```; as mentioned above, takes an instance of ```DataExtractor``` (after the ```extract_all``` method has been called), and replaces the instance DataFrames with their cleaned counterparts.

```clean_user_data(user_data)``` Takes the 'users' rds DataFrame as an argument and correctly formats phone numbers, dates and country codes, and also removes any NULL or erroneous entries

```clean_card_data(card_data)``` takes a DataFrame of card details as an argument and cleans the data to remove any erroneous values, NULL values or errors with formatting.

```clean_stores_data(stores_df)```  Takes the 'stores_df' retrieved from the API endpoint as an argument, removes the extra 'index' series, fixes the erroneous 'lat/latitude' columns and also formats the 'address', 'continent' and 'opening_date' columns, returning the cleaned DataFrame.

```clean_products_data(products_df)``` Takes the 'products_df' retrieved from S3 bucket as an argument, fixes spelling mistake in 'removed' series, gets ridof any null or erroneous rows, removes unnecessary index andformats the 'date_added' series. Finally, calls the ```convert_product_weights(products_df)``` method and returns the DataFrame.

```convert_product_weights(products_df)``` Takes the cleaned 'products_df' as an argument and formats the 'weight' series. This converts ml, oz and g into kg, handles multipacks(eg '6 x 50g') and multiplies the weight by 1000 for any products in 'homeware' and 'toys-and-games' where the product weight is below 0.004kg(eliminating an input error), returning the adjusted DataFrame.

```clean_orders_table()``` Takes the 'orders_table' retrieved from RDS as an argument, and removes unnecessary columns as required, returning the DataFrame.

```clean_date_details()``` Takes the 'date_details' table as an argument, removes erroneous/null values and casts the 'time_period' as a category, returning the DataFrame.

```format_phonenumber()``` is a method called within ```clean_user_data()```, once the 'phone_number' series has been pre-formatted. It formats phone numbers internationally by country code and raises an error if any entries don't
![image](https://github.com/user-attachments/assets/677ea338-003f-4ca4-9e16-71ebc67888ea)
 format correctly.

The ```universal_replace()``` method; as mentioned earlier, is a modified ```replace``` method that takes the following arguments:
- df: The DataFrame to be edited
- column: The series within the DataFrame which contains the values to be edited
- remove: The specific value(s); in '```str```' format (or optionally a list of strings if there are multiple values) to remove from all of the values in the column
- replace: The specific value; in '```str```' format to replace the removed value, if the user simply wants to delete the selection, the value can be set to ```''```
- condition(optional): Allows the user to specify certain rows when necessary by using one or more expressions
- instance(optional): Allows the user to decide whether the replacement takes place on the __first instance__ or __all instances__ of the 'replace' value in the data entry. The default is set to '1' (first instance), but if ```instance=0``` is passed as an argument, all instances will be affected.

Although not all of the replacements in ```DataCleaning``` are compatible with this method, it has been very helpful in keeping the cleaning methods tidy and consistent, and its utility is further extended with the ```universal_batch_replace()``` method.

The ```universal_batch_replace()``` method works by taking a DataFrame reference and a list of dictionaries of 'values to replace' in the format of the ```universal_replace()``` function;

```
values_to_replace = {'column': 'country_code',  'to_replace': 'GGB', 
                    'value': 'GB', 'condition': (df['country_code'] == 'GGB')},
                    {'column': 'address', 'to_replace': '\n', 
                    'value': ', ', 'instance': 0},
                    {'column': 'phone_number', 
                    'to_replace': ['(0)', '+', ' ', '.', '-', '(', ')']}

universal_batch_replace(user_data, values_to_replace)
```

The ```universal_append()``` method works in a similar way to ```universal_replace()```, except it simply adds a string value to the start of the data entries. I didn't need to append anything to the end of anything, so I didn't include the functionality - but this could be added on  as  later improvement if the project needed to become more scalable.
It takes the same df, column, insert and condition arguments as the ```universal_replace()``` method, all listed above.
