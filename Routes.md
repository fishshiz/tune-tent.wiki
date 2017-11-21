# Routes

## Frontend Routes
  * `/login`
  * `/signup`
  * `/dashboard`
  * `/artists/:artistId` Artist page
  * `/albums/:albumId` Album page
  * `/albums/:albumId/edit` Edit album form
  * `/albums/new` Upload Album
## HTML
---
  * `GET` `StaticPagesController#root`
## API Endpoints
---
### `users`
  * `GET /api/users/:userId` - Artist Page
  * `POST /api/users` - Sign Up
  * `PATCH /api/users/:userId` - Edit Page
  * `DELETE /api/users/:userId` - Delete Account
---
### `session`
  * `POST /api/session` - Login
  * `DELETE /api/session` - Logout
---
### `albums`
  * `GET /api/albums/:albumId` - Album Page
  * `POST /api/albums/new` - Upload
