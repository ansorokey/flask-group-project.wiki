### Habits
- A guest must be signed in to create, view, and edit habits
- A user should be able to create a habit from the quick-add bar
- A user should be able to change the details of a habit
- A user should hover over a habit and see the icon for the options menu appear
- A user should see the icon for the options menu disappear when not hovering over habit
- A user should be able to click the habit options icon and see the menu
- A user should be able to click the edit option and see the edit modal
- A user should be able to click the delete options and see the delete confirmation modal
- A user should be able to increment or decrement a habit's count using the corresponding buttons

Stretch Goals
- A user should be able to drag and drop to reorganize habits
- A user should be able to send a habit to the top or bottom of the list using the corresponding button in the habit options menu
- A user should be able to enter text into the main input bar, select habit as the type, and be presented with the habit edit menu


### ToDo's:

1. Listing All To-Dos:
* Story: As a registered user, I want to view all my to-do items so that I can keep track of tasks I've created.
    * Acceptance Criteria:
    * The system must display all the to-do items associated with my account.
    * The list should display the title and description of each to-do.
    * The items should be sorted by their creation date, with the latest first.
    * If I have no to-dos, the system should display a friendly message like "You have no to-dos yet!".
2. Viewing a Single To-Do:
* Story: As a registered user, I want to view the details of a specific to-do so that I can focus on its details and any additional information.
    * Acceptance Criteria:
    * The system must display the title and description of the selected to-do.
    * If I attempt to view a to-do that does not belong to me or doesn't exist, I should receive an appropriate error message.
3. Creating a New To-Do:
* Story: As a registered user, I want to add a new to-do item so that I can remember and track a new task.
    * Acceptance Criteria:
    * I should be able to input a title and description for the to-do.
    * The system should validate that the title is not empty.
    * Upon successful creation, I should receive a confirmation message.
    * The new to-do should be visible in my to-do list.
4. Updating a To-Do:
* Story: As a registered user, I want to modify an existing to-do so that I can keep its details updated.
    * Acceptance Criteria:
    * I should be able to update the title and description of the to-do.
    * The system should validate that the updated title is not empty.
    * If I attempt to modify a to-do that doesn't belong to me or doesn't exist, I should receive an error message.
    * The updated to-do details should reflect immediately in my to-do list.
5. Deleting a To-Do:
* Story: As a registered user, I want to delete a to-do item so that I can keep my list decluttered and remove tasks I no longer need.
    * Acceptance Criteria:
    * I should be able to select and delete a to-do from my list.
    * Upon successful deletion, the to-do should no longer appear in my list.
    * I should receive a confirmation message after deletion.
    * If I attempt to delete a to-do that doesn't belong to me or doesn't exist, I should receive an error message.