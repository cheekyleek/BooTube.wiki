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
| ```description```     | string        |                                |
| ```thumbnail_path``` ?| string        | not null, unique,              |  <-- bundle with content?
| ```content_path```   ?| string        | not null, unique               |  <-- AWS?
| ```created_at```      | datetime      | not null                       |
| ```updated_at```      | datetime      | not null                       |

* ```uploader_id``` references ```users```
* index on ```uploader_id```
* ```has_many comments```
* ```belongs_to uploader```

## **```comments```**

| **column name**       | **data type** | **details**                    |
|-----------------------|---------------|--------------------------------|
| ```id```              | integer       | not null, primary key          |
| ```body```            | text          | not null                       |
| ```commenter_id```    | integer       | not null, indexed, foreign key |
| ```video_id```        | integer       | not null, indexed, foreign key |
| ```created_at```      | datetime      | not null                       |
| ```updated_at```      | datetime      | not null                       |

* ```commenter_id``` references ```users```
* ```video_id``` references ```videos```
* index on ```commenter_id```
* index on ```video_id```
* ```belongs_to commenter```
* ```belongs_to video```

## **```likes```**

| **column name**       | **data type** | **details**                    |
|-----------------------|---------------|--------------------------------|
| ```id```              | integer       | not null, primary key          |
| ```comment_id```      | integer       | not null, indexed, foreign key |
| ```video_id```        | integer       | not null, indexed, foreign key |
| ```liker_id```        | integer       | not null, indexed, foreign key |
| ```created_at```      | datetime      | not null                       |
| ```updated_at```      | datetime      | not null                       |

* ```liker_id``` references ```users```
* ```comment_id``` references ```comments```
* ```video_id``` references ```videos```
& index on ```liker_id```
* index on ```commenter_id```
* index on ```video_id```
* ```belongs_to liker```
* ```belongs_to video```
* ```belongs to comment```

## **```dislikes```**

| **column name**       | **data type** | **details**                    |
|-----------------------|---------------|--------------------------------|
| ```id```              | integer       | not null, primary key          |
| ```comment_id```      | integer       | not null, indexed, foreign key |
| ```video_id```        | integer       | not null, indexed, foreign key |
| ```disliker_id```     | integer       | not null, indexed, foreign key |
| ```created_at```      | datetime      | not null                       |
| ```updated_at```      | datetime      | not null                       |

* ```disliker_id``` references ```users```
* ```comment_id``` references ```comments```
* ```video_id``` references ```videos```
& index on ```disliker_id```
* index on ```commenter_id```
* index on ```video_id```
* ```belongs_to disliker```
* ```belongs_to video```
* ```belongs to comment```

-------------------------------------------------------------------------
## questions:

- for video content path, are we using AWS?
- if using AWS, can we store thumbnail data with video?
- what to do about subscribers and streams?
- any missing / incorrect associations or indexes?
- is having dislikes too much of a stretch?