## Usage instructions

Once the dependencies are installed and the destination SQL database has been created, the python code can be executed.

An execution file ```build_sql_database.py``` has been included, which performs the following actions:
- Ask the user for relevant credentials
- Define an instance of DataExtractor
- Extract the required DataFrames into the DataExtractor instance
- Clean the DataFrames stored in the DataExtractor instance
- Upload all of the cleaned DataFrames into postgresql
- Run an SQL query to format the database

This can be executed from the command line by navigating to the project folder and running:

```
$ python3 build_sql_database.py
```



Alternatively, the user can create three YAML files in the downloaded repository folder, containing their credentials for AWS and PostgreSQL, as the DataExtractor class will need to access password-protected information:
- `db_creds.yaml`
    
    Should contain credentials for the source Amazon RDS database in the following format:
    ```
    TYPE: postgresql
    RDS_HOST: rds host
    RDS_PASSWORD: rds password
    RDS_USER: rds username
    RDS_DATABASE: postgres
    RDS_PORT: 5432
    ```

- `postgres_creds.yaml`

    Should contain credentials for the destination PostgreSQL database in the following format:
    ```
    database_type: postgresql
    database: database name
    user: postgres
    password: password
    host: localhost
    port: 5432
    ```

- `aws_creds.yaml`

    Should contain AWS access keys in the following format:
    ```
    access_key : access key,
    secret_access_key : secret access key
    ```
### Extracting & cleaning the data

Once these `YAML` files have been created, the data can be retrieved. This is accomplished with the following code:
```
from database_utils import DatabaseConnector
from data_extraction import DataExtractor
from data_cleaning import DataCleaning

de_instance = DataExtractor()
de_instance.extract_all()
```

After all of the data has been retrieved, the ```clean_all()``` method of the ```DataCleaning``` class may be called, by passing an instance of ```DataExtractor``` as an argument:


This will clean all of the data currently stored within the ```DataExtractor``` instance:
```
DataCleaning.clean_all(de_instance)
```

### Uploading the data
Finally, the ```DatabaseConnector.upload_all()``` method of the DatabaseConnector class can be called by passing the instance of ```DataExtractor``` as the argument:

```
DatabaseConnector.upload_all(de_instance)
```

When ```upload_all()``` is called, it will ask for user input(Y/N) to determine whether or not to use default values for database names, if the user selects 'Y', the following database names will be used:
- 'dim_users' 
- 'dim_card_details'
- 'dim_store_details'
- 'dim_products'
- 'orders_table'
- 'dim_date_times'


Alternatively, if the user selects 'N', they will have the option to choose the names of the respective tables. This, however, will prevent the alteration script from running, since it uses specific table names to make changes to the the SQL database. 
If you decide to use your own database names, please be aware that you will also need to edit both the `sql_alteration_script` & `sql_query_script` plain text files and update the table names within the SQL queries. This is a potential future development that will need addressing depending on how versatile the user needs the code to be.

### Formatting
At this stage, if the user has selected the default database values, the ```DatabaseConnector.run_sql_alteration_script()``` method may be called to format the database and create Primary & Foreign keys to complete the star-based database schema.

As soon as the alteration script has been run, the message 'sales_data successfully formatted' will print. The database is now ready to be queried.
![alt text](image-2.png)

NOTE: There is an additional plain text document `sql_query_script` containing several sample SQL queries that may be used to query the database.
