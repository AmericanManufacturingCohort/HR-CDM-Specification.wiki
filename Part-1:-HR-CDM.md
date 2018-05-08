# Human Resource Common Data Model (HR-CDM) Specification Document
### Version 0.2.2

## PART 1: HUMAN RESOURCES COMMON DATA MODEL (HR-CDM)
### 1.1 Introduction
 [[https://github.com/AmericanManufacturingCohort/AMC-CDM/blob/master/HR-CDM%20Diagram.png]]

### 1.2 Standardized HR Data Tables
#### 1.2.1 PERSON Table
This table is a direct copy of the OMOP CDM Person data table. The PERSON table contains records that uniquely identify each patient in the source data who is time at-risk to have clinical observations recorded within the source systems.

| Column                      | Required? | Data Type       | Description                                                                                           | 
|-----------------------------|-----------|-----------------|-------------------------------------------------------------------------------------------------------| 
| person_id                   | Yes       | Number, nominal | A unique identifier for each person.                                                                  | 
| gender_concept_id           | Yes       | Number, nominal | A foreign key that refers to a unique gender concept in the Clinical Data Standardized Vocabulary.    | 
| year_of_birth               | Yes       | Number, ordinal | The year of birth of the person, extracted from the date of birth.                                    | 
| month_of_birth              | No        | Number, ordinal | The month of birth of the person, extracted from the date of birth.                                   | 
| day_of_birth                | No        | Number, ordinal | The year of birth of the person, extracted from the date of birth.                                    | 
| birth_datetime              | No        | Datetime        | The date (and time) of birth of the person.                                                           | 
| race_concept_id             | Yes       | Number, nominal | A foreign key that refers to a unique race concept in the Clinical Data Standardized Vocabulary.      | 
| ethnicity_concept_id        | Yes       | Number, nominal | A foreign key that refers to a unique ethnicity concept in the Clinical Data Standardized Vocabulary. | 
| location_id                 | No        | Number, nominal | A foreign key to the place of residency for the person in the LOCATION table.                         | 
| provider_id                 | No        | Number, nominal | A foreign key to the primary care provider the person is seeing in the PROVIDER table.                | 
| care_site_id                | No        | Number, nominal | A foreign key to the site of primary care in the CARE_SITE table.                                     | 
| person_source_value         | No        | String, nominal | A key derived from the person identifier in the source data.                                          | 
| gender_source_value         | No        | String, nominal | The source code for the gender of the person as it appears in the source data.                        | 
| gender_source_concept_id    | No        | Number, nominal | A foreign key to the gender concept used in the source data.                                          | 
| race_source_value           | No        | String, nominal | The source code for the race of the person as it appears in the source data.                          | 
| race_source_concept_id      | No        | Number, nominal | A foreign key to the race concept used in the source data.                                            | 
| ethnicity_source_value      | No        | String, nominal | The foreign key to the ethnicity of the person as it appears in the source data.                      | 
| ethnicity_source_concept_id | No        | Number, nominal | A foreign key to the ethnicity concept used in the source data.                                       | 

#### 1.2.2 EMPLOYEE Table
The EMPLOYEE table is a specialized table that has a tied association to the PERSON table and it contains the extra information about a person’s employment.  The table is particularly active because it gets updated or regenerated every time new data are loaded to the CDM to reflect the most recent event happened to the employees.

| Column           | Required? | Data Type       | Description                            | 
|------------------|-----------|-----------------|----------------------------------------| 
| employee_id      | Yes       | String, nominal | A unique identifier for each employee. | 
| hired_date       | Yes       | Date            | The date of hiring an employee.        | 
| termination_date | Yes       | Date            | The date of terminating an employee.   | 
| retired_date     | Yes       | Date            | The date of retiring an employee.      | 

#### 1.2.3 HR_EVENT Table

| Column                     | Required? | Data Type       | Description                                                                                       | 
|----------------------------|-----------|-----------------|---------------------------------------------------------------------------------------------------| 
| hr_event_id                | Yes       | Number, nominal | A unique identifier for each HR event.                                                            | 
| employee_id                | Yes       | String, nominal | A foreign key to the base information about the employee in the EMPLOYEE table                    | 
| year_of_event              | Yes       | Number, ordinal | The year of HR event that the employee received from the company, extracted from the event date.  | 
| month_of_event             | Yes       | Number, ordinal | The month of HR event that the employee received from the company, extracted from the event date. | 
| day_of_event               | Yes       | Number, ordinal | The day of HR event that the employee received from the company, extracted from the event date    | 
| event_date                 | Yes       | Date            | The date of HR event that the employee received from the company.                                 | 
| hr_event_concept_id        | Yes       | Number, nominal | A foreign key that refers to a unique HR event concept in the HR Standardized Vocabulary.         | 
| hr_event_source_value      | No        | String          | The source code for the HR event as it appears in the source data.                                | 
| hr_event_source_concept_id | No        | String, nominal | A foreign key to the HR event concept used in the source data.                                    | 

#### 1.2.4 TRACK_RECORD Table

| Column                               | Required? | Data Type       | Description                                                                                                                                                                 | 
|--------------------------------------|-----------|-----------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------| 
| track_record_id                      | Yes       | Number. nominal | A unique identifier for each work location.                                                                                                                                 | 
| employee_id                          | Yes       | String, nominal | A foreign key to the base information about the employee in the EMPLOYEE table                                                                                              | 
| hr_event_id                          | Yes       | Number, ordinal | A foreign key to the HR event received by the employee in the HR_EVENT table                                                                                                | 
| year_of_record                       | Yes       | Number, ordinal | The year of the employee’s record, extracted from the recording date.                                                                                                       | 
| month_of_record                      | Yes       | Number, ordinal | The month of the employee’s record, extracted from the recording date.                                                                                                      | 
| day_of_record                        | Yes       | Number, ordinal | The day of the employee’s record, extracted from the recording date.                                                                                                        | 
| record_date                          | Yes       | Date            | The recording date about the employee                                                                                                                                       | 
| work_site_id                         | No        | Number, nominal | A foreign key to the place of work of the employee in the WORK_SITE table.                                                                                                  | 
| job_concept_id                       | Yes       | Number, nominal | A foreign key that refers to a unique job concept in the HR Standardized Vocabulary.                                                                                        | 
| employment_status_concept_id         | Yes       | Number, nominal | A foreign key that refers to a unique employment status concept in the HR Standardized Vocabulary.                                                                          | 
| employment_type_concept_id           | Yes       | Number, nominal | A foreign key that refers to a unique employment type concept in the HR Standardized Vocabulary.                                                                            | 
| job_source_value                     | No        | String          | The source code for the job as it appears in the source data.                                                                                                               | 
| job_source_concept_id                | No        | String, nominal | A foreign key to the job concept used in the source data.                                                                                                                   | 
| employment_status_source_ value      | No        | String          | The source code for the employment status as it appears in the source data. Employment status source codes are typically predefined and used as a flag raised by an action. | 
| employment_status_source_ concept_id | No        | String, nominal | A foreign key to the employment status concept used in the source data.                                                                                                     | 
| employment_type_source_              | No        | String          | The source code for the employment type as it appears in the source data. Employment type source codes are such are 'Full-Time' or 'Part-Time'.                             | 
| value                                |           |                 |                                                                                                                                                                             | 
| employment_type_source_              | No        | String, nominal | A foreign key to the employment type concept used in the source data.                                                                                                       | 
| concept_id                           |           |                 |                                                                                                                                                                             | 
| business_unit_source_value           | No        | String          | The source code for the business unit name as it appears in the source data.                                                                                                | 
| business_unit_source_concept         | No        | String, nominal | A foreign key to the business unit concept used in the source data.                                                                                                         | 
| _id                                  |           |                 |                                                                                                                                                                             | 
| department_source_value              | No        | String          | The source code for the department name as it appears in the source data.                                                                                                   | 
| department_source_concept_id         | No        | String, nominal | A foreign key to the department concept used in the source data.                                                                                                            | 
| annual_salary                        | No        | Number, ratio   | The amount of salary that an employee received every year.                                                                                                                  | 

#### 1.2.5 WORK_SITE Table

| Column                 | Required? | Data Type       | Description                                                                                                       | 
|------------------------|-----------|-----------------|-------------------------------------------------------------------------------------------------------------------| 
| work_site_id           | Yes       | Number, nominal | A unique identifier for each work site.                                                                           | 
| location_id            | No        | Number, nominal | A foreign key to the geographic location in the LOCATION table, where the detailed address information is stored. | 
| work_site_source_value | No        | String          | The identifier for the work site in the source data, stored as a data reference 

#### 1.2.6 LOCATION Table

| Column                | Required? | Data Type       | Description                                                                                                                    | 
|-----------------------|-----------|-----------------|--------------------------------------------------------------------------------------------------------------------------------| 
| location_id           | Yes       | Number, nominal | A unique identifier for each geographic location.                                                                              | 
| address_1             | No        | String          | The address field 1, typically used for the street address, as it appears in the source data.                                  | 
| address_2             | No        | String          | The address field 2, typically used for additional detail such as buildings, suites, floors, as it appears in the source data. | 
| city                  | No        | String, nominal | The city name as it appears in the source data                                                                                 | 
| state                 | No        | String, nominal | The state name as it appears in the source data.                                                                               | 
| zip                   | No        | Number, nominal | The zip or postal code as it appears in the source data.                                                                       | 
| county                | No        | String, nominal | The county name as it appears in the source data.                                                                              | 
| location_source_value | No        | String          | The verbatim information that is used to uniquely identify the location as it appears in the source data.                      | 


#### 1.2.7 SITE_EVENT Table

| Column                       | Required? | Data Type       | Description                                                                      | 
|------------------------------|-----------|-----------------|----------------------------------------------------------------------------------| 
| site_event_id                | Yes       | Number, nominal | A unique identifier for each business event.                                     | 
| work_site_id                 | Yes       | Number, nominal | A foreign key to the base information about the work site in the WORK_SITE table | 
| year_of_event                | Yes       | Number, ordinal | The year of the site event, extracted from the event date.                       | 
| month_of_event               | No        | Number, ordinal | The month of the site event, extracted from the event date.                      | 
| day_of_event                 | No        | Number, ordinal | The day of the site event, extracted from the event date.                        | 
| event_date                   | No        | Date            | The date of site event.                                                          | 
| site_event_concept_id        | No        | Number, ordinal | The source code about the name of the work site                                  | 
| site_event_source_value      | No        | String          | The source code about the operational business unit                              | 
| site_event_source_concept_id | No        | String, ordinal | The source code about the status of the site  


#### 1.2.8 LOGBOOK Table

| Column                   | Required? | Data Type       | Description                                                                                                                           | 
|--------------------------|-----------|-----------------|---------------------------------------------------------------------------------------------------------------------------------------| 
| logbook_id               | Yes       | Number, nominal | A unique identifier for each logbook record.                                                                                          | 
| work_site_id             | Yes       | Number, nominal | A foreign key that refers to the work site in the WORK_SITE table, where the detailed information is stored.                          | 
| site_event_id            | Yes       | Number, nominal | A foreign key that refers to the turnaround event in the SITE_EVENT table, where the detailed turnaround event information is stored. | 
| year_of_record           | Yes       | Number, ordinal | The year of site’s record, extracted from the recording date                                                                          | 
| month_of_record          | No        | Number, ordinal | The month of site’s record, extracted from the recording date                                                                         | 
| day_of_record            | No        | Number, ordinal | The day of site’s record, extracted from the recording date                                                                           | 
| record_date              | No        | Date            | The recording date about the work site.                                                                                               | 
| site_name                | No        | String          | The source code about the name of the work site                                                                                       | 
| site_owner               | No        | String          | The source code about the owner of the work site                                                                                      | 
| site_type_concept_id     | No        | Number, ordinal | A foreign key that refers to a work site type concept in the HR Standardized Vocabulary.                                              | 
| site_status_concept_id   | No        | Number, ordinal | A foreign key that refers to a unique site status concept in the HR Standardized Vocabulary.                                          | 
| site_type_source_value   | No        | String          | The source code about the type of the work site (e.g., Plant, Office, etc)                                                            | 
| site_status_source_value | No        | String          | The source code about the status of the site                                                                                          | 
