The primary mechanism by which we persist and retrieve data in the application is through a RESTful API. In building the MVP, we need the RESTful API endpoints described in the following sections.

## API Endpoints
| Endpoint | Method | Query Params | Description |
| -------- | ------ | ------------ | ----------- |
| `/api/user` | `POST` |     | Create a new user |
|             | `GET`  | `t` | Full text search for teachers by name |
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
|               | `GET`  | `q` | Full text search for schools |
| `/api/login` | `POST` | | Authenticate a user by way of their mobile number and password |
| `/api/logout` | `GET` | | Logs a user out |

## JSON Schema
The following schemas are defined for the various RESTful API endpoints described in the previous section.

| Endpoint | Method | Schema |
| -------- | ------ | ------ |
| `/api/user` | `POST` | **Compulsory Common Fields**<br />`name` The person's first name<br />`surname` The person's surname<br />`type` User type (can be `student`, `teacher`, `parent`, `principal`, `admin`)<br /><br />**Fields for `student`**<br />`mobile` The student's mobile number<br />`password` The student's password<br />`email` E-mail address (*optional*)<br /><br />**Fields for `teacher`**<br />Teacher profiles can be created by students, and so are not necessarily linked to a system user until such time that the teacher themselves signs up. If the teacher is signing up for their own user account, the following fields are to be supplied.<br />`mobile` The teacher's mobile number<br />`password` Password (*optional*)<br />`email` E-mail address (*optional*)<br />`subjects` A JSON array of values indicating which grade they teach and which subject, such as: `[ {"grade": 11, "subject": "Physical Science"}, {"grade": 12, "subject": "Biology"} ]` |
| | `GET` | For teacher search, the following response could be received: `[{"name": "Someone", "surname": "Teacher", "mobile": "0821231234", "id": 23, "subjects": []}]` |
| `/api/feedback/rating` | `POST` | `value` An integer number between 1 (bad) and 5 (great)<br />`teacherId` The database ID (long integer) of the teacher in question<br />`comment` A comment regarding the rating (*optional*) |
TBC...

## Authentication
At present, the thinking is to use some kind of token-based authentication scheme. (TBC)