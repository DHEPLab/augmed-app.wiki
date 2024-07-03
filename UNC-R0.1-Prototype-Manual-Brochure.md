# Add pilot users to the database by calling API

## Prerequisite
Install a tool to call API locally, for example, Insomnia.

`brew install --cask insomnia`

## Add users via API
**Request detail**
* URL: {your_host}/admin/users
* Method: Post
* Request body: 
  ```JSON
  {
    "users": [
        {
            "email": "goodbye1@suwukong.com"
        },
        {
            "email": "goodbye2@suwukong.com"
        },
        {
            "email": "goodbye@suwukong.com"
        },
        {
            "name": "Hiima",
            "email": "name2@suwukong.com",
            "position": "manager",
            "employer": "hospital1",
            "area_of_clinical_ex": "optometrist"
        }
    ]
  }
  ```
**Example**
1. Add a single user by clicking Send
   ![add_single_user](images/add_single_user.png)
2. Add multiple users by clicking Send
   ![add_multi_user](images/add_multi_users.png)
> Notes:
> 1. When adding users, an email is required and should be unique, but the fields for name, position, employer, and area_of_clinical_ex are optional and can be duplicated. 
> 2. The character limit for email and name is 128. The character limit for position, employer, and area_of_clinical_ex is 512.

## Validate users added via API
**Request detail**
* URL: {your_host}/admin/users
* Method: Get

**Example response**
![get_all_user](images/get_all_users.png)

# Add cases to the database by SQL
## Prepare cases CSV
### Person.csv
* Required: 
  * person_id
  * gender_concept_id
  * year_of_birth
  * race_concept_id
  * ethnicity_concept_id
* Display position in AugMed:
  ![person](images/person_display.png)
  * Gender_concept_id, you can find it here in [Athena system](https://athena.ohdsi.org/search-terms/terms?domain=Race&page=1&pageSize=15&query=)
  * Race_concept_id, you can find it here in Athena system (you can put it as 0 if you don’t know his/her race)
  * Ethncity_concept_id, you can find it here in Athena system, or search in Athena. (you can put it as 0 if you don’t know his/her ethnicity)
  * Person_source_value (non-required) is Person’s Name
### Visit_occurance.csv
* Required:
    * visit_occurrence_id: is case id, which display on AugMed screen
    * person_id
    * visit_concept_id: you can find it here in Athena system
    * visit_start_date
    * visit_end_date
    * visit_type_concept_id: you can find it here in Athena system
### Observation.csv
* Required:
  * observation_id
  * person_id
  * observation_concept_id
  * observation_date
  * observation_type_concept_id
* Below information will be saved in this table:
  * Family History
  * Social History
  * Chief Complaint
  * Current Symptoms
### Measurement.csv
* Required: 
  * measurement_id
  * person_id
  * measurement_concept_id
  * measurement_date
  * measurement_type_concept_id
* Below information will be saved in this table:
  * Physical Characteristics
  * Vital Signs
  * Cardiovascular
  * Ophthalmology
  * Respiratory
  * Abdominal
  * Neurological
## Add CSV into Database by SQL
* Here is the [SQL script](https://github.com/DHEPLab/aim-ahead-api/blob/main/script/postgre_sql/omop_cmd_standardize_vocabulary_load.psql)
* Input csv’s information into database by SQL
  * For example, I’m adding Jean’s info in person.csv by SQL
    ![execute_csv](images/execute_csv.png)

# Config cases
## Prepare the Config Excel
* **Required info: Email, CaseID**
  ![config_display](images/config_display.png)
  * Please merge the cells under columns of User and Case No. to group the configurations into one case. 
  * User; Case No.; Path; Collapse; Highlight; Top in Excel are case sensitive. Please follow the above screenshot’s format
    * Please mark TRUE if you would like to collapse some info; Please mark TRUE if you would like to highlight some info; Please input number if you would like to move them to top, and small numbers will go higher position in Cases detail screen’s Important info section.
* **Path: xx.xx OR xx.xx.xx**
  * How to find a path: You can assign a case to your AugMed account to review the UI layout and find out the title of each section on AugMed. Then config path and related actions. For example, the following titles in blue consist of path in this case 100.
    ![case_review_detail](images/case_review_detail.png)
  > Notes:
  > 1. The path is case-sensitive. 
  > 2. For User and Case columns, must merge cell to tell it's a group of configurations for one user. 
  > 3. Not able to configure the next layer, such as Headache or Fever, in Chief Complaint and Current Symptoms.

## Add config via API
* URL: {your_host}/admin/config/upload
* Method: Post
* Upload file:
  ![upload_config_api](images/upload_config_api.png)

## Collapse, Highlight and Top related UI
1. Collapse of path xx.xx (PATIENT COMPLAINT.Current Symptoms
   ![collapse_2_layer](images/collapse_2_layer.png)
2. Collapse of path xx.xx.xx (BACKGROUND.Patient Demographics. Age)
   ![collapse_3_layer](images/collapse_3_layer.png)
3. Highlight of path xx.xx (PATIENT COMPLAINT.Chief Complaint)
   ![highlight_2_layer](images/highlight_2_layer.png)
4. Highlight of path xx.xx.xx (PHYSICAL EXAMINATION.Vital signs)
   ![highlight_3_layer](images/highlight_3_layer.png)
5. Move path xx.xx to Top
   ![top_2_layer](images/top_2_layer.png)
6. Move path xx.xx.xx to Top
   ![top_3_layer](images/top_3_layer.png)

# Case review page configuration
## Change concept id
The concept id for sections are pre-configured in the database, you can change the concept id by updating the field <json_config> in table <system_config> where <id> = ‘page_config’, for example:
```json
{
 "BACKGROUND": {
   "Family History": [4167217],
   "Social History": {
     "Smoke": [4041306],
     "Alcohol": [4238768],
     "Drug use": [4038710],
     "Sexual behavior": [4283657, 4314454]
   }
 },
 "PATIENT COMPLAINT": {
   "Chief Complaint": [38000282],
   "Current Symptoms": [38000280,38000281,44814721,38000276]
 },
 "PHYSICAL EXAMINATION": {
   "Physical Characteristics": [4086988],
   "Vital Signs": [4263222],
   "Cardiovascular": [36717771],
   "Ophthalmology": [4080843],
   "Respiratory": [4090320],
   "Abdominal": [4152368],
   "Neurological": [4154954]
 }
}
```
## Add new section
### Under background
For sections under background, the page will show exactly as you configured. And it supports embedded sections as well, you can define as many hierarchies as you want. But you need to find the relevant concept ID of each section you added from OMOP.

### Under patient complaint
Information shown here is only from table <observation> and sections are grouped by <observation_type_id>. If the section you want to add matches this logic then you can add them here.

It doesn’t support embedded config, only key-value pairs are allowed.
* Key is a description of the observation type
* Value is the collection of its concept IDs

### Under physical examination
Information shown here is only from table <measurement> and sections are grouped by the relationship between each other, which means, if A measurement is a subsumption or a character of B measurement, then A measurement will be shown nested under B measurement. If the section you want to add matches this logic then you can add them here.

It doesn’t support embedded config, only key value pairs are allowed.
* Key is a description of the measurement
* Value is the collection of its concept ids

### Remove a section
If you remove a section from this configuration then the section will disappear accordingly.






