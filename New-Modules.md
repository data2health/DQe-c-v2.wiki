## Adding a New Module

The DQe-c-v2 tool is set up such that modules are independent of each other. This allows for an easy set up for users to add additional modules. The only requirement for any new module is that it needs to import the query.py file. This is because the query file is used to set up the tool. Any new modules that are added should live in the modules directory.

## Setting Up the Configurations

The query module reads in the config.json file, which has the set up information. Below is an example of a config.json file.

Note: Each of the variables in the configuration file need to be filled in.
```
"DBMS": "Database Management System",
```
* Currently supported and tested options:
    * "postgresql"
    * "sql server"
* Currently supported but untested options:
    * "oracle"
    * "redshift"

"database": "name of the database",
```
"CDM": "Common Data Model",
```
* Current supported options:
    * "OMOPV5_0"  # OMOP CDM version 5.0
    * "OMOPV5_2"  # OMOP CDM version 5.2
    * "OMOPV5_3"  # OMOP CDM version 5.3
    * "PCORI3"    # PCORI version 3
    * "PCORI31"   # PCORI version 3.1
```
"schema": "schema of your clinical tables",

"vocabulary schema": "schema of your vocabulary tables?",

"Credentials": {
    "User": "username",
    "Password": "password"
},

"ConnectionDetails": {
    "Host": "ex. localhost",
    "Port": "ex. 8080",
    "Driver": "{ODBC Driver 13 for SQL Server}"  # This is only necessary for SQL Server
},

"Organization": "Name of your organization",

"Name": "Who are you?"
```
## What is the Query Module?

The query module is what connects all of the individual modules as seen in the tool's structure diagram. It first reads in the configurations and creates the connections to the databases as well as saving other important information the user has inputted. The other modules then import the query module to use the database connection to query and create reports. The individual modules write all of the results to a .csv formatted file, which then is saved to a reports directory. The "outputReport" function is called from the query module to output the reports.

If you’re using a unique database, be sure to add the specific connection to the database. To keep in line with the current tool’s structure, you can add the specific connection in the query module which can later be imported in your module.

The query module also sets up the Database Management System (DBMS) using the Common Data Model (CDM) provided in the config.json file. If the DBMS you’re using is unique, then add the path to the new DBMS in the query module so that it is read in properly.

Note:
There is a file called diff.py which processes the datasets to reflect the current state of the database so that there are no errors running a query because a table does not exist. If you are not going to use diff.py, please make sure to check for errors to ensure that the table exists before running your query. 

Write tests in the new module keeping in mind that there should not be any dependencies with other modules unless you specifically want that.

For your queries, use the connection from the query module. Once the data is collected, then run the query function to output the report, which will write the result of your tests to a .csv file under the report folder the query file created.

How to add visualizations?

All of the visualizations of the reports are created in the report markdown file (modules/report.Rmd), which is mostly written in R. To add a new visualization, add in the R code where you would like it to be displayed.

How to run the tool?

In order to run the new module, you need to import it in the DQe-c.py file and call it. The DQe-c.py file is the main file which runs the whole DQe-c tool and generates the HTML report with all of the visualizations.

