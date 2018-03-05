### Users Table 

| id | username | session_token | password_digest | image_url | following_users (FK) | 
|---|---|---|---|---|---|


### Photos Table 

| id | user_id (FK) | likes | current_user_likes 
|---|---|---|---|

### Comments Table 

| id | photo_id (FK) | comment_parent_id (FK) | user_id (FK) |
|---|---|---|---|

