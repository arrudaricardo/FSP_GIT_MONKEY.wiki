# Database Schema

## users
| colum name      | datatype | details                   |   |
|-----------------|----------|---------------------------|---|
| id              | integer  | not null, primary key     |   |
| email           | string   | not null, indexed, unique |   |
| username        | string   | not null, indexed, unique |   |
| password_digest | string   | not null                  |   |
| session_token   | string   | not null, indexed, unique |   |
| created_at      | datetime | not null                  |   |
| updated_at      | datetime | not null                  |   |
* index on username, unique: true
* index on email, unique: true
* index on session_token, unique: true

## repositories
| columname  | datatype | details                        |   |
|------------|----------|--------------------------------|---|
| id         | integer  | not null, primary key          |   |
| name       | string   | not null, indexed              |   |
| owner_id   | integer  | not null, indexed, foreign key |   |
| created_at | datetime | not null                       |   |
| updated_at | datetime | not null                       |   |
* index on owner_id
* owner_id references users
* index on name