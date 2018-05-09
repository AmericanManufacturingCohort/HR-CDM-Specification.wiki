# EMPLOYEE

The EMPLOYEE table is a specialized table that has a tied association to the PERSON table and it contains the extra information about a person’s employment.  The table is particularly active because it gets updated or regenerated every time new data are loaded to the CDM to reflect the most recent event happened to the employees.

| Column           | Required? | Data Type       | Description                            | 
|------------------|-----------|-----------------|----------------------------------------| 
| employee_id      | Yes       | String, nominal | A unique identifier for each employee. | 
| hired_date       | Yes       | Date            | The date of hiring an employee.        | 
| termination_date | Yes       | Date            | The date of terminating an employee.   | 
| retired_date     | Yes       | Date            | The date of retiring an employee.      | 
