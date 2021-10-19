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

* Foreign Key category_id references Categories.id
* Foreign Key user_id references Users.id

### Categories 
|  column name | data type  | details   |
|---|---|---|
| id | integer | not null, primary key |
| category_name | string | not nullable, unique |
| project_id | integer | nullable |

* Foreign Key project_id references Projects.id

### Pledges
|  column name | data type  | details   |
|---|---|---|
| id | integer | not null, primary key |
| amount | integer | not nullable |
| user_id | integer | not nullable |
| project_id | integer | not nullable |

* Foreign Key user_id references Users.id
* Foreign Key priject_id references Projects.id



## Schema Diagram
![](https://github.com/kristopher-castillo/october-21-group-proj/blob/main/Database-Schema%20(2).png)