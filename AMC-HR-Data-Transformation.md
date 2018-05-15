### 2.1 Data Mapping

![](https://github.com/AmericanManufacturingCohort/AMC-CDM/blob/master/HR-CDM%20Tables.png)



#### 2.1.1 PERSON Table

| Column                      | Source Column in AMC Tables       | External Source               | 
|-----------------------------|-----------------------------------|-------------------------------| 
| person_id                   | (not applicable)                  | (Auto-increment ID Generator) | 
| gender_concept_id           | (not applicable)                  | OMOP Gender Vocabulary        | 
| year_of_birth               | birth_dt. Note: Extract the year  | --                            | 
| month_of_birth              | birth_dt. Note: Extract the month | --                            | 
| day_of_birth                | birth_dt. Note: Extract the day   | --                            | 
| birth_datetime              | birth_dt                          | --                            | 
| race_concept_id             | (not applicable)                  | OMOP Race Vocabulary          | 
| ethnicity_concept_id        | (not applicable)                  | OMOP Ethnicity Vocabulary     | 
| location_id                 | (not applicable)                  | Table: LOCATION               | 
| provider_id                 | (not applicable)                  | Table: PROVIDER               | 
| care_site_id                | (not applicable)                  | Table: CARE_SITE              | 
| person_source_value         | eessno                            | --                            | 
| gender_source_value         | sex                               | --                            | 
| gender_source_concept_id    | (not applicable)                  | AMC Gender Vocabulary         | 
| race_source_value           | --                                | --                            | 
| race_source_concept_id      | (not applicable)                  | AMC Race Vocabulary           | 
| ethnicity_source_value      | ethnicity                         | --                            | 
| ethnicity_source_concept_id | (not applicable)                  | AMC Ethnicity Vocabulary      | 

#### 2.1.2 EMPLOYEE Table

| Column               | Source Column in AMC Tables                                                                                         | External Source | 
|----------------------|---------------------------------------------------------------------------------------------------------------------|-----------------| 
| employee_id          | eessno                                                                                                              | --              | 
| hired_datetime       | effdtdt. Note: The date corresponds to an action 'Hire'. Pick the latest date when multiple dates were found.       | --              | 
| termination_datetime | effdtdt. Note: The date corresponds to an action 'Terminated'. Pick the latest date when multiple dates were found. | --              | 
| retired_datetime     | effdtdt. Note: The date corresponds to an action 'Retirement'. Pick the latest date when multiple dates were found. | --              | 

#### 2.1.3 HR_EVENT Table

| Column                               | Source Column in AMC Tables      | External Source                 | 
|--------------------------------------|----------------------------------|---------------------------------| 
| hr_event_id                          | (not applicable)                 | (Auto-increment ID Generator)   | 
| employee_id                          | eessno                           | --                              | 
| year_of_event                        | effdtdt. Note: Extract the year  | --                              | 
| month_of_event                       | effdtdt. Note: Extract the month | --                              | 
| day_of_event                         | effdtdt. Note: Extract the day   | --                              | 
| event_datetime                       | effdtdt                          | --                              | 
| event_concept_id                     | (not applicable)                 | HR Event Vocabulary             | 
| job_concept_id                       | (not applicable)                 | HR Job Vocabulary               | 
| employment_status_concept_id         | (not applicable)                 | HR Employment Status Vocabulary | 
| employment_type_concept_id           | (not applicable)                 | HR Employment Type Vocabulary   | 
| work_site_id                         | (not applicable)                 | Table: WORK_SITE                | 
| annual_salary                        | annual                           | --                              | 
| event_source_value                   | action                           | --                              | 
| event_source_concept_id              | (not applicable)                 | AMC HR Event Vocabulary         | 
| job_source_value                     | jobtitle                         | --                              | 
| job_source_concept_id                | (not applicable)                 | AMC Job Vocabulary              | 
| employment_status_source_ value      | empstats                         | --                              | 
| employment_status_source_ concept_id | (not applicable)                 | AMC Action Vocabulary (internally developed by consortium)          | 
| employment_type_source_              | emptype                          | --                              | 
| value                                |                                  |                                 | 
| employment_type_source_              | (not applicable)                 | AMC Action Vocabulary           | 
| concept_id                           |                                  |                                 | 

#### 2.1.4 TRACK_RECORD Table

| Column                               | Source Column in AMC Tables      | External Source                  | 
|--------------------------------------|----------------------------------|----------------------------------| 
| track_record_id                      | (not applicable)                 | (Auto-increment ID Generator)    | 
| employee_id                          | eessno                           | --                               | 
| hr_event_id                          | (not applicable)                 | Table: HR_EVENT                  | 
| year_of_record                       | effdtdt. Note: Extract the year  | --                               | 
| month_of_record                      | effdtdt. Note: Extract the month | --                               | 
| day_of_record                        | effdtdt. Note: Extract the day   | --                               | 
| record_date                          | effdtdt                          |                                  | 
| work_site_id                         | (not applicable)                 | Table: WORK_SITE                 | 
| job_concept_id                       | (not applicable)                 | HR Job Title Vocabulary          | 
| employment_status_concept_id         | (not applicable)                 | HR Employment Status Vocabulary  | 
| employment_type_concept_id           | (not applicable)                 | HR Employment Type Vocabulary    | 
| job_source_value                     | jobtitle                         | --                               | 
| job_source_concept_id                | jobcode                          | AMC Job Title Vocabulary         | 
| employment_status_source_ value      | work_state                       | --                               | 
| employment_status_source_ concept_id | (not applicable)                 | AMC Employment Status Vocabulary | 
| employment_type_source_              | emptype                          | --                               | 
| value                                |                                  |                                  | 
| employment_type_source_              | (not applicable)                 | AMC Employment Type Vocabulary   | 
| concept_id                           |                                  |                                  | 
| business_unit_source_value           | bundesc                          | --                               | 
| business_unit_source_concept_id      | --                               | --                               | 
| department_source_value              | deptname                         | --                               | 
| department_source_concept_id         | (not applicable)                 | AMC Department Vocabulary        | 
| annual_salary                        | annual                           | --                               | 

#### 2.1.5 WORK_SITE Table

| Column                 | Source Column in AMC Tables | External Source               | 
|------------------------|-----------------------------|-------------------------------| 
| work_site_id           | (not applicable)            | (Auto-increment ID Generator) | 
| location_id            | (not applicable)            | Table: LOCATION               | 
| work_site_source_value | locatcd                     | --                            | 

#### 2.1.6 LOCATION Table

| Column                | Source Column in AMC Tables        | External Source               | 
|-----------------------|------------------------------------|-------------------------------| 
| location_id           | (not applicable)                   | (Auto-increment ID Generator) | 
| address_1             | --                                 | --                            | 
| address_2             | --                                 | --                            | 
| city                  | locatdes, need a string extraction | --                            | 
| state                 | locatdes, need a string extraction | --                            | 
| zip                   | --                                 | --                            | 
| county                | --                                 | --                            | 
| location_source_value | locatdes                           | --                            | 

#### 2.1.7 SITE_EVENT Table

| Column                       | Source Column in AMC Tables | External Source               | 
|------------------------------|-----------------------------|-------------------------------| 
| site_event_id                | (not applicable)            | (Auto-increment ID Generator) | 
| work_site_id                 | (not applicable)            | Table: WORK_SITE              | 
| year_of_event                | --                          | --                            | 
| month_of_event               | --                          | --                            | 
| day_of_event                 | --                          | --                            | 
| event_date                   | --                          | --                            | 
| site_event_concept_id        | (not applicable)            | HR Site Event Vocabulary      | 
| site_event_source_value      | --                          | --                            | 
| site_event_source_concept_id | (not applicable)            | AMC Site Event Vocabulary     | 

#### 2.1.8 LOGBOOK Table

| Column                   | Source Column in AMC Tables | External Source               | 
|--------------------------|-----------------------------|-------------------------------| 
| logbook_id               | (not applicable)            | (Auto-increment ID Generator) | 
| work_site_id             | (not applicable)            | Table: WORK_SITE              | 
| site_event_id            | (not applicable)            | Table: SITE_EVENT             | 
| year_of_record           | --                          | --                            | 
| month_of_record          | --                          | --                            | 
| day_of_record            | --                          | --                            | 
| record_date              | --                          | --                            | 
| site_name                | locatdes                    | --                            | 
| site_owner               | locatdes, extract ownership | --                            | 
| site_status_concept_id   | (not applicable)            | HR Site Status Vocabulary     | 
| site_status_source_value | --                          | --                            | 

