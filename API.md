The primary mechanism by which we persist and retrieve data in the application is through a RESTful API. In building the MVP, we need the RESTful API endpoints described in the following sections.

## API Endpoints
| Endpoint | Method | Query Params | Description |
| -------- | ------ | ------------ | ----------- |
| `/api/user` | `POST` |     | Create a new user |
|             | `GET`  | `q` | Full text search for teachers by name |
|             | `PUT`  |     | Update a user profile |
| `/api/feedback/rating` | `POST` | | Create a new rating for a teaching (from student's perspective) |
|                        | `GET`  | | List all of the ratings that I've made |
|                        | `PUT`  | | Update details of a rating I've made previously |
|                        | `DELETE` | `id` | Delete the rating with the given ID |
| `/api/feedback/incident` | `POST` | | For a student to lodge a new incident against a teacher |
|                          | `GET` | | List all of the incidents I've lodged previously |
|                          | `PUT` | | Update an incident I've lodged previously |
|                          | `DELETE` | `id` | Delete the incident with the given ID |
| `/api/school` | `POST` | | Create a new school in the system |
|               | `GET`  | `q` | Full text search for schools by name |
| `/api/login` | `POST` | | Authenticate a user by way of their mobile number and password |
| `/api/logout` | `GET` | | Logs a user out |

## JSON Schema
The following schemas are defined for the various RESTful API endpoints described in the previous section.

| Endpoint | Method | Schema |
| -------- | ------ | ------ |
| `/api/user` | `POST` | `{"firstName": "<string>", "surname": "<string>", "mobile": "<string>", "email": "<optional_string>"}`|
TBC...

## Authentication
At present, the thinking is to use some kind of token-based authentication scheme. (TBC)