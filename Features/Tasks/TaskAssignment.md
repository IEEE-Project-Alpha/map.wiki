# ## Assignment Process

- Tasks are assigned to users manually or automatically (e.g., based on role or previous task completion).
- Task assignees must accept the task before it appears in their task list.
- Team leads or admins can assign tasks to users within their teams.

## User Flow

1. Admin or lead assigns a task to a user
2. User is notified of the task and accepts or rejects it
3. Once accepted, the task moves to the user's "In Progress" list
4. User submits task upon completion

## Notification

- Upon assignment: "You have been assigned a new task."
- Upon submission: "Task [Task Name] is awaiting review."

## Example Backend Logic

```ts
if (!userIsEligibleForTask(user, task)) {
  throw new Error('User cannot be assigned this task');
}
task.assignedTo.push(user._id);
task.save();
```
