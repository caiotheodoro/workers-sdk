---
"miniflare": patch
"wrangler": patch
"@cloudflare/vitest-plugin": patch
---

Include Workflow rollback outcomes in local instance statuses

Local Workflow instances now include the documented `rollback` field in `instance.status()`. After registered rollback handlers finish, the status reports whether compensation completed or failed, including the rollback failure error. When no rollback ran, the field is `null`, matching the production Workers API instead of omitting the field.
