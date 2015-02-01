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

user_id, courses: list of course codes, separated by commas

### Get nearby users in courses:
Example: GET close_users/CSC384,CSC373,CSC463/43.659469/-79.397301/50/

Example JSON output:

 {
CSC384: [
{
name: "Test User",
lon: -79.397647,
reg_date: "2015-01-31 23:33:13.132797+00:00",
id: 1,
lat: 43.659596,
reg_id: "0"
}
],
CSC463: [
{
name: "Bob",
lon: -79.397229,
reg_date: "2015-02-01 00:26:14.588844+00:00",
id: 2,
lat: 43.65952,
reg_id: "0"
}
],
CSC373: [
{
name: "Test User",
lon: -79.397647,
reg_date: "2015-01-31 23:33:13.132797+00:00",
id: 1,
lat: 43.659596,
reg_id: "0"
}
]
}

### Create New Conversation
POST new_conversation/

name

Response: Conversation ID

### List Conversations
GET list_conversations/

### Add User To Conversation
POST add_to_conversation/

conv_id, user_id

### Send and Broadcast Message To Conversation
POST post_message/

conv_id, author (string representing author's name), content