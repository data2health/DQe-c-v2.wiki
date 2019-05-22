### Description for the Indicators module coming soon.

Adding Clinical Indicator Tests
The main goal of the Indicators test is to assess the completeness or availability of different clinical metrics (Blood pressure, medications, smoking status, etc.) The final output of this test is a list of clinical variables and their relative missingness in patients. This is reported as, percentage of patients missing the queried concepts. The test is carried out in the Indicator.py file, but the variables for each test are in the Indicators.json file.

The format of the Indicators.json is as such

[
    {
        "indicator name": "blood pressure",
        "table": "MEASUREMENT", 
        "col": "measurement_concept_id", 
        "label": "BP",
        "concepts": [45876174,4326744]
    },
    {
        "indicator name": "Conditions",
        "table": "condition_occurrence",
        "col": "condition_occurrence_id",
        "label": "Condition",
        "concepts": false
    }
]
In order to add a new test, add a new curly bracket section to the list and include the five variables

indicator name: The indicator name is only for human readability but should describe the clinical variable.
table: This is the name of the table in the CDM that will be queried for the clinical variable.
col: This is the column in the above table that will checked for the presence of the concepts.
label: How the results of the test will be labeled in the final visualization.
concepts: This is a list of the possible concept_ids or values of the clinical concept that will be looked for in the column above. If this field is labeled "false", the indicator test will just check for NULLs and nonsense values, counting the presence of a string or integer as a positive finding in the respective patient.
Adding a new block will automatically incorporate those variables as a test. The results of the test will be added to the file report and visualized in the dashboard.