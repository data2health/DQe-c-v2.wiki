## Adding a New Module

The DQe-c-v2 tool is set up such that modules are independent of each other. This allows for an easy set up for users to add additional modules. The only requirement for any new module is that it needs to import the query.py file. This is because the query file is used to set up the tool. Any new modules that are added should live in the modules directory.

## Setting Up the Configurations

The query module reads in the config.json file, which has the set up information. Below is an example of a config.json file.

**NOTE**: Each of the variables in the configuration file need to be filled in.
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

The query module is what connects all of the individual modules as seen in the tool's <a href="https://github.com/data2health/DQe-c-v2/blob/master/README.md#module-workflow">diagram</a>. It first reads in the configurations and creates the connections to the databases as well as saving other important information the user has inputted. The other modules then import the query module to use the database connection to query and create reports.

Here's an example of the config.json file being read in:
```
with open(config_file) as json_file:
            self.config = json.load(json_file)

self.CDM: str = self.config["CDM"].upper()
if self.CDM == "":
    raise NameError(f"A Common Data Model (CDM) has not been defined in {config_file}")
elif self.CDM not in ["PCORNET3","PCORNET31","OMOPV5_0","OMOPV5_2","OMOPV5_3"]:
    raise NameError(f"{self.CDM} is not a valid Common Data Model")

self.organization: str = self.config["Organization"]
self._user: str = self.config["Credentials"]["User"]
self._password: str = self.config["Credentials"]["Password"]
self.database: str = self.config["database"]
self.host: str = self.config["ConnectionDetails"]["Host"]
self.port: str = self.config["ConnectionDetails"]["Port"]
self.schema: str = self.config["schema"]
self.vocab_schema: str = self.config["vocabulary schema"]
```
The query module also sets up the Database Management System (DBMS) using the Common Data Model (CDM) provided in the config.json file. If the DBMS you’re using is unique, then add the path to the new DBMS in the query module so that it is read in properly. For example:
```
self.DQTBL: object = {
                      "PCORNET3": pandas.read_csv("./CDMs/DQTBL_pcornet_v3.csv"),
                      "PCORNET31": pandas.read_csv("./CDMs/DQTBL_pcornet_v31.csv"),
                      "OMOPV5_0": pandas.read_csv("./CDMs/DQTBL_omop_v5_0.csv"),
                      "OMOPV5_2": pandas.read_csv("./CDMs/DQTBL_omop_v5_2.csv"),
                      "OMOPV5_3": pandas.read_csv("./CDMs/DQTBL_omop_v5_3.csv")
                      # ADD NEW COMMON DATA MODELS HERE
                     }[self.CDM]
```
**Note**:
There is a file called diff.py which processes the datasets to reflect the current state of the database so that there are no errors running a query because a table does not exist. **If you are not going to use diff.py, please make sure to check for errors to ensure that the table exists before running your query**.

Currently the tool has functions that set up connections to Oracle, PostgreSQL, Redshift, and SQL Server.
```
def Oracle(self):
        conn = oracle.connect(self._user + "/" + self._password + "@" + self.database)
        return conn

def PostgreSQL(self):
        conn = postgresql.connect(database=self.database,
                                  user=self._user,
                                  password=self._password,
                                  host=self.host,
                                  port=self.port)
        return conn

def Redshift(self):
        conn = postgresql.connect(database=self.database,
                                  user=self._user,
                                  password=self._password,
                                  host=self.host,
                                  port=self.port)
        return conn

def SQLServer(self):
        driver: str = self.config["ConnectionDetails"]["Driver"]
        conn = sqlserver.connect("DRIVER=" + driver +
                                 ";SERVER=" + self.host +
                                 ";DATABASE=" + self.database +
                                 ";UID=" + self._user +
                                 ";PWD=" + self._password)
        return conn
```
If you’re using a unique database, be sure to add the specific connection to the database. To keep in line with the current tool’s structure, you can add the specific connection in the query module which can later be imported in your module.

Write tests in the new module keeping in mind that there should not be any dependencies with other modules **unless you specifically want that**.

For your queries, use the connection from the query module. Once the data is collected, the individual modules write all of the results to a .csv formatted file, which is then saved to a reports directory. The "outputReport" function is called from the query module to output the reports, which looks like this:
```
def outputReport(self, report_df, report_filename):
    reportFolder = self.getOutputDirectory()
    report_df.to_csv(f"{reportFolder}/{report_filename}", index=False)
```

## How to add visualizations?

All of the visualizations of the reports are created in the report markdown file (modules/report.Rmd), which is mostly written in R. To add a new visualization, add in the R code where you would like it to be displayed.

## How to run the tool?

In order to run the new module, you need to import it in the DQe-c.py file and call it. The DQe-c.py file is the main file which runs the whole DQe-c tool and generates the HTML report with all of the visualizations.