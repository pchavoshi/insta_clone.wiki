### Users Table 

| column name | data type | details |
|---|---|---|
| id | integer | |
| username | string | presence, true, uniqueness, true |
| session_token | integer | presence, true | 
| password_digest | integer | presence, true |




### Photos Table 

| id | user_id (FK) | likes | current_user_likes 
|---|---|---|---|

### Comments Table 

| id | photo_id (FK) | comment_parent_id (FK) | user_id (FK) |
|---|---|---|---|

