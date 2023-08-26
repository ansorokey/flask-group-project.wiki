# Backend API Routes

## Users
### GET all users
- Returns a list of user dictionaries
- GET /api/users/
- REQ Body: NONE
- Successful Response:
-- Status Code: 200
-- Headers: 
  - Content-Type: application/json
- RES Body: 
```
{
    "users": [
        {
            "email": "demo@aa.io",
            "id": 1,
            "username": "Demo"
        },

    ]
}
```
## Habits
### GET all habits of current user
Returns an array of the habits belonging to signed-in user
Requires Authentication
GET /api/habits
Example Body: None
Successful Response: 
Status Code: 200
Headers: 
  - Content-Type: application/json
Body: 
```
  [{
    'id': 7,
    'userId': 4,
    'title': 'Walk Luna',
    'notes': 'Two laps around the block',
    'difficulty': 'Easy',
    'frequency': 1,
    'strength': 'Neutral',
    'posCount':0,
    'negCount': 0,
    'createdAt': '2023-08-22 18:51:53',
    'updatedAt': '2023-08-22 18:51:53'
  }]
```

### CREATE a new habit
Returns the newly created habit
Requires Authentication
POST /api/habits
Example Body:
```
{
  'user_id': 8,
  'title: 'Do the dishes'
}
```
Successful Response: 
Status Code: 200
Headers: 
  - Content-Type: application/json
Body: 
```
  [{
    'id': 14,
    'userId': 8,
    'title': 'Do the dishes',
    'notes': '',
    'difficulty': 'Easy',
    'frequency': 1,
    'strength': 'Neutral',
    'posCount':0,
    'negCount': 0,
    'createdAt': '2023-08-22 18:51:53',
    'updatedAt': '2023-08-22 18:51:53'
  }]
```

### UPDATE a habit
Returns the habit with updated values
Requires Authentication
PUT /api/habits/<habit_id>
Example Body: 
```
{
  'habit_id': 14,
  frequency: 2
}
```
Successful Response: 
Status Code: 200
Headers: 
  - Content-Type: application/json
Body: 
```
  [{
    'id': 8,
    'userId': 4,
    'title': 'Do the dishes',
    'notes': 'Two laps around the block',
    'difficulty': 'Easy',
    'frequency': 1,
    'strength': 'Neutral',
    'posCount':0,
    'negCount': 0,
    'createdAt': '2023-08-22 18:51:53',
    'updatedAt': '2023-08-22 19:27:79'
  }]
```

### DELETE a habit
Returns a success message
Requires Authentication
DELETE /api/habits/<habit_id>
Example Body: None
Successful Response: 
Status Code: 200
Headers: 
  - Content-Type: application/json
Body: 
```
{ 'message': 'success' }
```

## To-Dos
### List all to-dos for a user
- Endpoint: /users/<int:user_id>/todos
- Method: GET
- Description: Fetches all to-do items linked with the specified user_id.
- Expected Response: 

```
[
  {
    "id": 1,
    "title": "Buy groceries",
    "description": "Get milk, bread, and cheese",
    "user_id": 123
  },
  {
    "id": 2,
    "title": "Go to the gym",
    "description": "Leg day workout",
    "user_id": 123
  }
]
```


### View a single to-do for a user
- Endpoint: /users/<int:user_id>/todos/<int:todo_id>
- Method: GET
- Description: Retrieves one to-do item linked with the given user_id and todo_id.
- Expected Response:json

`{ "id": 1, "title": "Buy groceries", "description": "Get milk, bread, and cheese", "user_id": 123 }`

- Error Response:json

`{"error": "ToDo not found"}`


### Create a new to-do for a user
- Endpoint: /users/<int:user_id>/todos
- Method: POST
- Payload:json

`{ "title": "Finish project", "description": "Complete the final report and review code" }`

- Expected Response:json

`{ "id": 3, "title": "Finish project", "description": "Complete the final report and review code", "user_id": 123 }`

### Update a to-do for a user
- Endpoint: /users/<int:user_id>/todos/<int:todo_id>
- Method: PUT
- Payload:json

`{ "title": "Visit doctor", "description": "Routine check-up at 3 pm" }`

- Expected Response:json

`{ "id": 2, "title": "Visit doctor", "description": "Routine check-up at 3 pm", "user_id": 123 }`

- Error Response:json

`{"error": "ToDo not found"}`

### Delete a to-do for a user
- Endpoint: /users/<int:user_id>/todos/<int:todo_id>
- Method: DELETE
- Description: Removes the to-do item with the given todo_id linked to the user_id.
- Expected Response:json

`{"message": "Deleted successfully"}`

- Error Response:json

`{"error": "ToDo not found"} `

## Daily Routes:
### GET ALL DAILIES BY CURRENT USER:
	/api/dailies 
	GET
	Auth Required (User must be signed in)
	RESPONSE:
```
	{Dailies: [
		{
		 “id”: 1,
 “user_Id”: 1,
 “title”: “Water House Plants”, 
 “description” : “Give palm tree a full water can amount and give cactus a little spray” ,
 “repeats_frame”: 1,
 “repeats_frequency” : 2,
 “streak”: 5,
 “completed” : false,
 “due_date” : “2023-09-10”,
 “created_at”: “2023-07-10”,
 “updated_at” : “2023-07-15”
},
]}
```

### GET DAILY BY ID
	/api/dailies/<id>
	GET
	AUTH Required (signed in user must be user on daily)
	RESPONSE:
```
{

 “id”: 1,
 “user_Id”: 1,
 “title”: “Water House Plants” ,
 “description” : “Give palm tree a full water can amount and give cactus a little spray” ,
 “repeats_frame”: 1,
 “repeats_frequency” : 2,
 “streak”: 5,
 “completed” : false,
 “due_date” : “2023-09-10”,
 “created_at”: “2023-07-10”,
 “updated_at” : “2023-07-15”
}
```

### CREATE NEW DAILY
	/api/dailies
	POST
	AUTH: User must be signed in
	REQ: 
```
		{
		“title” : “Clean out Fridge”,
		“description”: “Take out any leftovers, wipe down shelves, check for expired items to toss” ,
		“repeats_frame”: 7,
		“repeats_frequency”: 1
}
```

RES: 
```
{
 “id”: 1,
 “user_Id”: 1,
 “title”: “Water House Plants” ,
 “description” : “Give palm tree a full water can amount and give cactus a little spray” ,
 “repeats_frame”: 1,
 “repeats_frequency” : 2,
 “streak”: 5,
 “completed” : false,
 “due_date” : “2023-09-10”,
 “created_at”: “2023-07-10”,
 “updated_at” : “2023-07-15”
}
```

### UPDATE DAILY
	/api/daily/<id>
	PUT
	AUTH: (signed in user must be owner of daily)
	REQ: 
```
		{
		“title” : “Clean out Fridge”,
		“description”: “Take out any leftovers, wipe down shelves, check for expired items to toss” ,
		“repeats_frame”: 7,
		“repeats_frequency”: 1
}
```

RES: 
```
{
 “id”: 1,
 “user_Id”: 1,
 “title”: “Water House Plants” ,
 “description” : “Give palm tree a full water can amount and give cactus a little spray” ,
 “repeats_frame”: 1,
 “repeats_frequency” : 2,
 “streak”: 5,
 “completed” : false,
 “due_date” : “2023-09-10”,
 “created_at”: “2023-07-10”,
 “updated_at” : “2023-07-15”
}
```

### DELETE DAILY
	/api/daily/<id>
	DELETE
	AUTH: User must be owner of daily
	RES:
	`{“Message”: “Successfully deleted”}`
