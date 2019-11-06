# Database Schema

## users
| `colum name`    |`datatype`| `details`                 |   
|-----------------|----------|---------------------------|
| id              | integer  | not null, primary key     |   
| email           | string   | not null, indexed, unique |   
| username        | string   | not null, indexed, unique |   
| avatar_image    | string   |                           |   
| password_digest | string   | not null                  |   
| session_token   | string   | not null, indexed, unique |   
| created_at      | datetime | not null                  |   
| updated_at      | datetime | not null                  |   
* index on username, unique: true
* index on email, unique: true
* index on session_token, unique: true

## repositories
|`colum name`|`datatype`| `details`                      | 
|------------|----------|--------------------------------|
| id         | integer  | not null, primary key          |   
| name       | string   | not null, indexed              |   
| owner_id   | integer  | not null, indexed, foreign key |   
| description| string   | not null                       |  
| created_at | datetime | not null                       |   
| updated_at | datetime | not null                       |   
* index on owner_id
* owner_id references users
* index on name
* index on [:name, :owner_id], unique: true


## issues
|`colum name`|`datatype`| `details`                      | 
|------------|----------|--------------------------------|
| id         | integer  | not null, primary key          |
| repo_id    | integer  | not null, indexed, foreign key |
| author_id  | integer  | not null, indexed, foreign key |
| title      | text     | no null                        |
| body       | text     | no null                        |
| open       | boolean  | no null, default true          |
| created_at | datetime | not null                       |
| updated_at | datetime | not null                       |
* index on repo_id
* repo_id references repositories 
* index on author_id 
* author_id references users
* index on [:title, :repo_id], unique: true


## Comments
|`colum name`|`datatype`| `details`                      | 
|------------|----------|--------------------------------|
| id         | integer  | not null, primary key          |
| issue_id   | string   | not null, indexed, foreign key |
| user_id    | integer  | not null, indexed, foreign key |
| body       | text     | no null                        |
| created_at | datetime | not null                       |
| updated_at | datetime | not null                       |
* index on issue_id
* issue_id references issues
* index on user_id
* user_id references users
