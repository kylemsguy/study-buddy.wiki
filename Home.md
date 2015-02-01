### Register users:
POST register_user/

user_name, user_email, reg_id

Response: user's ID

### List users:
GET list_users/

### Test POST requests page:
GET serv_post/

### Update a user's coordinates:
POST update_coords/

user_id, lat, long

### List courses:
GET list_courses/

### Assign courses to a user:
POST add_courses/

user_id, courses_str: list of course codes, separated by commas

### Get nearby users in courses:
Example: GET close_users/CSC384,CSC373,CSC463/43.659469/-79.397301/50/