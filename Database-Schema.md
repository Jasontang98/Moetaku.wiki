## `Users`
column name| data type| details
----------- | ----------- | ----------- 
id| integer| not null, primary key
firstName| string| not null
lastName| string| not null
username| string| not null, unique
hashedPassword| binary| not null
email| string| not null, unique
created_at| datetime| not null
updated_at| datetime| not null

## `Articles`
column name| data type| details
----------- | ----------- | ----------- 
id| integer| not null, primary key
title| string| not null
body| string| not null
users_id| integer| not null, foreign key
created_at| datetime| not null
updated_at| datetime| not null
* `user_id` references `users` table

## `Comments`
column name| data type| details
----------- | ----------- | ----------- 
id| integer| not null, primary key
body| text| not null
article_id| integer| not null, foreign key
user_id| integer| not null, foreign key

created_at| datetime| not null
updated_at| datetime| not null
* `article_id` references `article` table
* `user_id` references `users` table

## `Likes`
column name| data type| details
----------- | ----------- | ----------- 
id| integer| not null, primary key
article_id| integer| not null, foreign key
user_id| integer| not null, foreign key
* `article_id` references `article` table
* `user_id` references `users` table

## `Bookmarks`
column name| data type| details
----------- | ----------- | ----------- 
id| integer| not null, primary key
article_id| integer| not null, foreign key
user_id| integer| not null, foreign key
* `article_id` references `article` table
* `user_id` references `users` table

