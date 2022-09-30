# Postgres Database Schema

## **```users```**

| **column name**       | **data type** | **details**               |
|-----------------------|---------------|---------------------------|
| ```id```              | integer       | not null, primary key     |
| ```username```        | string        | not null, indexed, unique |
| ```email```           | string        | not null, indexed, unique |
| ```password_digest``` | string        | not null                  |
| ```session_token```   | string        | not null, indexed, unique |
| ```created_at```      | datetime      | not null                  |
| ```updated_at```      | datetime      | not null                  |

* index on ```username, unique: true```
* index on ```email, unique: true```
* index on ```session_token, unique: true```
* has_many ```uploaded_videos```
* has_many ```subscribers```
* has_many ```comments```
* has_many ```likes```

## **```videos```**

| **column name**       | **data type** | **details**                    |
|-----------------------|---------------|--------------------------------|
| ```id```              | integer       | not null, primary key          |
| ```title```           | string        | not null                       |
| ```uploader_id```     | integer       | not null, indexed, foreign key |
| ```thumbnail_path```  | string        | not null, unique               |  <-- bundle with content?
| ```content_path```    | string        | not null, unique               |  <-- AWS?
| ```created_at```      | datetime      | not null                       |
| ```updated_at```      | datetime      | not null                       |

* ```uploader_id``` references ```users```
* index on ```uploader_id```
* index on ```session_token, unique: true```
* ```belongs_to uploader```