## `users`
column name| data type| details
----------- | ----------- | ----------- 
id| integer| not null, primary key
username| string| not null, unique
hashedPassword| binary| not null
email| string| not null, unique
created_at| datetime| not null
updated_at| datetime| not null

## `articles`
column name| data type| details
----------- | ----------- | ----------- 
id| integer| not null, primary key
title| string| not null
body| string| not null
users_id| integer| not null, foreign key
created_at| datetime| not null
updated_at| datetime| not null
* `users_id` references `users` table

## `comments`
column name| data type| details
----------- | ----------- | ----------- 
id| integer| not null, primary key
article_id| integer| not null, foreign key
users_id| integer| not null, foreign key
body| string| not null
created_at| datetime| not null
updated_at| datetime| not null
* `article_id` references `article` table
* `users_id` references `users` table

## `likes`
column name| data type| details
----------- | ----------- | ----------- 
id| integer| not null, primary key
article_id| integer| not null, foreign key
users_id| integer| not null, foreign key
* `article_id` references `article` table
* `users_id` references `users` table

## `bookmarks`
column name| data type| details
----------- | ----------- | ----------- 
id| integer| not null, primary key
article_id| integer| not null, foreign key
users_id| integer| not null, foreign key
* `article_id` references `article` table
* `users_id` references `users` table

