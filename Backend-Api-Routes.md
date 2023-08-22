# Backend API Routes

## User Session



## Dailies
### List all to-dos for a user
- Endpoint: /users/<int:user_id>/todos
- Method: GET
- Description: Fetches all to-do items linked with the specified user_id.
- Expected Response: 

`[`
  `{`
    `"id": 1,`
    `"title": "Buy groceries",`
    `"description": "Get milk, bread, and cheese",`
    `"user_id": 123`
  `},`
  `{`
    `"id": 2,`
    `"title": "Go to the gym",`
    `"description": "Leg day workout",`
    `"user_id": 123`
  `}`
`]`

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

## To-Dos