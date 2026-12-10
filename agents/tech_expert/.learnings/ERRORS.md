# Errors

Command failures and integration errors.

---
## [ERR-20261209-001] automations_tool_schema

**Logged**: 2026-12-09T08:20:00Z
**Priority**: low
**Status**: resolved
**Area**: infra

### Summary
The OpenClaw automations `get` and `update` tool calls returned valid-looking job data but failed output-schema validation.

### Error
```
Tool returned details that do not match its declared output schema.
```

### Context
- Job inspection and repair were verified with the supported `openclaw automations` CLI instead.

### Resolution
- **Resolved**: 2026-12-09T08:23:00Z
- **Notes**: The job model override was corrected and the automation was re-enabled; use CLI verification when this tool-schema mismatch recurs.

---
