# Backend Routes

## HTML
* `GET / StaticPagesController#root`

## API Endpoints

### users
* `GET /api/users` - returns the user information of displayed chirps and for the User Search feature
* `POST /api/users` - sign up
### session
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### repositories 
* `GET /api/repositories/:id` - return repository by id
* `POST /api/repositories/`- create a repository (require data: owner, name)
* `GET /api/repositories/` - return repository (filtered by data/params)
* `PATCH /api/repositories/:id `- edit a repository 
* `DELETE /api/repositories/:id` - remove a repository

### issues
* `GET /api/repositories/:id/issues/:id` - return issue by id
* `GET /api/repositories/:id/issues/` - return all issues for the repository id
* `POST /api/repositories/:id/issues/`- create new issue 
* `PATCH /api/repositories/:id/issues/ `- edit a issue 
* `DELETE /api/repositories/:id/issues/:id` - destroy issue

### comments
* `GET /api/repositories/:id/issues/:id/comments/:id` - return comment by id
* `GET /api/repositories/:id/issues/:id/comments/` - return all comments for the issue id
* `POST /api/repositories/:id/issues/id:/comments/` - create new comment 
* `PATCH /api/repositories/:id/issues/:id/comments/ `- edit a comment 
* `DELETE /api/repositories/:id/issues/:id/comments/:id` - destroy comment
