# Adding a New Module

The DQe-c-v2 tool is set up such that modules are independent of each other. This allows for an easy set up for users to add additional modules. The only requirement for any new module is that it needs to import the query.py file. This is because the query file is used to set up the tool. Any new modules that are added should live in the modules directory.

# What is the query.py file?

The query file reads in the config.json file, which has the set up information. Below is an example of a config.json file.
```
Config example
```
EXPLAIN CONFIG FILE!

Once the configurations are read in, the query file will create the connections to the databases, which will later be used in the modules.

If you’re using a unique database, be sure to add the specific connection to the database. To keep in line with the current tool’s infrastructure, you can add the specific connection in the query file which you can later import in your module.

The query file also sets up the Database Management System (DBMS) using the Common Data Model (CDM) provided in the config.json file. If the DBMS you’re using is unique, then add the new DBMS in the query file so that it is read in properly.

Note:
There is a file called diff.py which processes the datasets to reflect the current state of the database so that there’re aren’t errors when running a query because a table doesn’t exist. If you’re not going to use diff.py, please make sure to check for errors to ensure that the table exists before running your query. 

The query file also contains function calls to create reports which are saved in the report folder.

Write tests in the new module keeping in mind that there shouldn’t be any dependencies with other modules unless you specifically want that.

For your queries, use the connection from the query file. Once the data is collected, then run the query function to output the report, which will write the result of your tests to a .csv file under the report folder the query file created.

How to add visualizations?

All of the visualizations of the reports are created in the report markdown file (modules/report.Rmd), which is mostly written in R. To add a new visualization, add in the R code where you would like it to be displayed.

How to run the tool?

In order to run the new module, you need to import it in the DQe-c.py file and call it. The DQe-c.py file is the main file which runs the whole DQe-c tool and generates the HTML report with all of the visualizations.

