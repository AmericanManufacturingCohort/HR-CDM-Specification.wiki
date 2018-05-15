This plant-year table contains one row per year per work site and describes ownership status of the work site for that year. 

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

## Notes:
* Years for which no data is entered take on data from last entry.