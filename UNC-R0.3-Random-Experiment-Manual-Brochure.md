# Config Case’s AI Prediction Text
## Prepare case_prediction.csv
* **Required: id, visit_occurance_id, important_note, created_timestamp**
![case_prediction_csv](images/case_prediction_csv.png)
  * Important_note content should be in `""`
  * Created_timestamp, please follow above format
## Input case’s AI Prediction Text into database by SQL
* Here is the AQL script:
    ```postgresql
    \COPY case_prediction FROM '$OMOP_DATA_SOURCE_PATH/case_prediction.csv' WITH DELIMITER ',' CSV HEADER;
    ```
* Use the PSQL tool to run scripts. Please noted to use correct csv path.
  * For example, I’m adding case 920’s AI Prediction text
    ![success_input_case_prediction](images/success_input_case_prediction.png)
## Validate Case’s AI Prediction Text in database
Check table `case_prediction` in database

# Config display and randomly assign to users
Config display only and randomly assign case to users

## Prepare the Config CSV
* **Required info: Config ID**
  ![config_display_csv_v3](images/config_display_csv_v3.png)
  * Adjacent Rows with the same Config ID will be considered as one display. NOTE:
    * In CSV, please do not enter the same Config ID apart from each other.
  * Please add a Config ID with blank Path/Collapse/Highlight/Top, if you would like users randomly assigned a default display, which contains no collapse/highlight or Important Note, as above Config ID 4.
  * Config ID; Path; Collapse; Highlight; Top in CSV are case-sensitive. Please follow the above screenshot’s format
    * Please mark TRUE if you would like to collapse some info; Please mark TRUE if you would like to highlight some info; Please input number if you would like to move them to the top, and small numbers will go higher position in the case detail screen’s Important info section.
    * If there is an AI Prediction in Path, and it’s Top collum contains number, which means the AI Prediction text will show up in Important Note section on case detail screen with configured order.

* **Path: xx.xx OR xx.xx.xx**
  * How to find a path: You can assign a case to your AugMed account to review the UI layout and find out the title of each section on AugMed. Then config path and related actions. For example, the following titles in blue consist of path in this case 100.
    ![case_review_detail](images/case_review_detail.png)
  > Notes:
  > 1. The path is case-sensitive. 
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

