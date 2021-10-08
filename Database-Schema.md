## Tables in Database

### Users
|  column name | data type  | details   |
|---|---|---|
| id | integer  | not null, primary key  |
| username  | varchar(25)  | not null, unique |
| hashedPassword  | varchar  | not null |
| email  | varchar(50)  | not null, unique |
| money | float | nullable

### Projects
|  column name | data type  | details   |
|---|---|---|
| id | integer | not null, primary key |
| title | string | not null, unique |
| description | text | not null |
| goal | int | not null |
| image_url | string | not null
| category_id | integer | not null|
| user_id | integer | not null





## Schema Diagram
![](https://github.com/kristopher-castillo/october-21-group-proj/blob/main/database-schema.png)