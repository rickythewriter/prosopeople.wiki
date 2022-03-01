`/api/auth/`
* GET - authenticates user

`/api/auth/login`
* GET - logs in user

`/api/auth/logout`
* GET - logs out user

`/api/auth/signup`
* POST - creates user

`/api/auth/unauthorized`
* GET - returns unauthorized JSON when authentication fails

`/api/users/`
* GET - returns all users

`/api/users/:id`
* GET - return user with id

`/api/users/:id/people`
* GET - retrieves dossiers that a user has created
* POST - creates a new dossier for a user

`/api/users/:id/people/:person_id/entries`
* POST - creates an entry associated with a dossier created by the user

`api/user/:id/tags`
* POST - creates a new tag

`api/:id/people/:person_id/tags/:tag_id`
* POST - associate a tag with a dossier

`/api/people/:id/`
* GET  - retrieves selected dossier
* POST - update details associated with a dossier
* DELETE - delete a dossier

`/api/people/:id/entries`
* GET - retrieves entries associated with a dossier
* DELETE - delete all entries within a dossier

`/api/people/:id/tags`
* GET - retrieves tags associated with a dossier

`/api/people/:id/tags`
* DELETE - dissociate a tag from a dossier

`/api/entries/:id`
* GET - retrieve selected entry
* PUT - update entry
* DELETE - delete entry

`/api/tags/:id`
* DELETE - delete a tag

`/api/tags/:id/people`
* GET - return dossiers associated with a tag