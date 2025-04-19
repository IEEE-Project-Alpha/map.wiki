## Purpose

Define high-level roles that apply across the entire platform.

## List of Global Roles

- `SuperAdmin`: Full backend access (for dev team only)
- `Admin`: Platform-level moderation
- `Regular`: Default role for new users
- `Banned`: Restricted access

## Permissions Matrix

| Action                 | SuperAdmin | Admin | Regular | Banned |
|------------------------|------------|-------|---------|--------|
| Access Admin Panel     | ✅         | ✅    | ❌      | ❌     |
| Create Teams           | ✅         | ✅    | ✅      | ❌     |
| Access All Chats       | ✅         | ✅    | ❌      | ❌     |
| Modify User Accounts   | ✅         | ✅    | ❌      | ❌     |
| Use App Normally       | ✅         | ✅    | ✅      | ❌     |

## Notes

- Global roles are separate from Team Roles.
- Global Admins do not override team-specific permissions unless explicitly required.
