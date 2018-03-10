## Front End Routes 

* `/signIn`
* `/signUp`
* `/feed`
* `/users/userId`
* `/home `

-- may need to include routes for photo form + photo show page depending on modal y/n

## Endpoints 

### `session `

* `POST api/session `

* `DELETE api/session `

### `users`

* `POST api/users`

* `GET api/users/:id`

-- may add an edit user option 

### `photos`

* `GET api/photos/:id`

* `POST api/photos`

* `DELETE api/photos/:id`

* `PATCH api/photos/:id`

### `comments`

* `DELETE api/photos/photo_id/comments/:id`

* `PATCH api/photos/photo_id/comments/:id`

* `POST api/photos/photo_id/comments`

### `likes`

* `POST api/photos/photo_id/likes`

* `DELETE api/photos/photo_id/likes`

### `follows`

* `POST api/users/user_id/follows`

* `DELETE api/users/user_id/follows/follow_id`


