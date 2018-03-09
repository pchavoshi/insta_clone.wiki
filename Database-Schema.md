### Users Table 

| column name | data type | details |
|---|---|---|
| id | integer | |
| username | string | presence, true, uniqueness, true |
| session_token | string | presence, true | 
| password_digest | string | presence, true |


### Photos Table 

| column name | data type | details |
|---|---|---|
| id | integer | | 
| user_id | integer | foreign key, presence, true |
| caption | text | presence, true |


### Comments Table 
*make sure these entries are deleted upon photo deletion 

| column name | data type | details |
|---|---|---|
| id | integer | | 
| photo_id | integer | foreign key, presence, true | 
| comment_parent_id | integer | foreign key | 
| user_id | integer | foreign key, presence, true | 

*if going to implement comment likes need a user_id/comments_id "likes" join table 


### Follows Join Table 

| column name | data type | details |
|---|---|---|
| following_id | integer | user_id foreign key, presence, true | 
| user_id | integer | foreign key, presence, true | 

### Likes Join Table 

| column name | data type | details |
|---|---|---|
| user_id | integer | foreign key, presence, true | 
| photo_id | integer | foreign key, presence, true | 
