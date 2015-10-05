The primary mechanism by which we persist and retrieve data in the application is through a RESTful API. In building the MVP, we need the RESTful API endpoints described in the following sections.

| Endpoint | Operation | Query Params | Description |
| -------- | --------- | ------------ | ----------- |
| `/api/user` | `POST` |     | Create a new user |
|             | `GET`  | `q` | Full text search for teachers by name |
|             | `PUT`  |     | Update a user profile |
| `/api/feedback/rating` | `POST` | | Create a new rating for a teaching |