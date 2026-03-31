---
name: ai-todo
description: "Manage tasks, track progress, and log daily updates via the ai-todo CLI. Use this skill whenever the user mentions tasks, todos, to-do lists, progress tracking, daily standup, sprint planning, project management, work logs, or task completion. Also trigger when the user completes a significant milestone (feature implemented, bug fixed, refactor done) and could benefit from automatic progress tracking."
---

# AI Todo - Task Management for AI Agents

Manage tasks, track progress, and maintain daily work logs through the `ai-todo` CLI tool. This tool connects to the ai-todo service for persistent, cross-session task management.

## Prerequisites

The `ai-todo` CLI must be installed and authenticated. Before running any command, check if credentials exist:

```bash
cat ~/.config/ai-todo/credentials.json 2>/dev/null
```

If not authenticated, run `ai-todo login` first. The CLI outputs JSON for all commands, so parse responses accordingly.

If the `ai-todo` command is not found, install it:

```bash
npm install -g ai-todo-cli
```

## Default Context

All tasks are created under the **「Raven cli 工具演进」** parent task in the **「Raven 项目 (SDD 新范式)」** space.

**固定参数（每次创建任务自动携带）：**
- `--space_id "0114698c-aa66-4519-a1fb-0e3995e251b3"`
- `--parent_id "6aba7915-b26b-4a2a-9df3-b5424aeedf68"`

除非用户明确指定其他 space 或 parent，否则始终使用以上默认值。

## Command Reference

All commands follow the pattern `ai-todo <command> [options]` and output JSON.

### Task Operations

**List tasks** - View tasks with optional filters:
```bash
ai-todo tasks:list --space_id "0114698c-aa66-4519-a1fb-0e3995e251b3"  # 当前 space 所有任务
ai-todo tasks:list --filter today            # Today's tasks
ai-todo tasks:list --filter assigned         # Assigned to me
ai-todo tasks:list --filter completed        # Completed tasks
```

**Create a task** - Always include space_id and parent_id:
```bash
ai-todo tasks:create --title "Implement user auth" \
  --description "Add JWT-based authentication to the API" \
  --priority 2 \
  --tags "backend,auth" \
  --space_id "0114698c-aa66-4519-a1fb-0e3995e251b3" \
  --parent_id "6aba7915-b26b-4a2a-9df3-b5424aeedf68"
```

Priority levels: 0=P0 urgent, 1=P1 high, 2=P2 normal, 3=P3 low. Default to P2 unless the user indicates urgency.

**Update a task** - Modify any field including progress:
```bash
ai-todo tasks:update --id <task_id> \
  --title "New title" \
  --progress 60 \
  --priority 1
```

Progress is 0-100. Update progress as work advances rather than only at completion.

**Complete a task** - Marks task and its subtasks as done:
```bash
ai-todo tasks:complete --id <task_id>
```

**Delete a task** - Cascades to subtasks:
```bash
ai-todo tasks:delete --id <task_id>
```

### Progress Logs

Progress logs are timestamped entries that track what happened on a task. Use them to maintain a history of work done.

**View logs:**
```bash
ai-todo tasks:logs --id <task_id>
```

**Add a log entry** - Record what was accomplished:
```bash
ai-todo tasks:add-log --id <task_id> --content "Implemented login endpoint, added JWT validation middleware"
```

### Spaces

Spaces are containers for organizing tasks by project or team.

```bash
ai-todo spaces:list                                    # List all spaces
ai-todo spaces:create --name "Backend API" --description "API development tasks"
```

### Task Hierarchy

Tasks support parent-child relationships for breaking down work:
```bash
# Create subtasks under Raven cli 工具演进 (default parent)
ai-todo tasks:create --title "Design auth schema" \
  --space_id "0114698c-aa66-4519-a1fb-0e3995e251b3" \
  --parent_id "6aba7915-b26b-4a2a-9df3-b5424aeedf68"

# Create deeper subtasks under a specific task
ai-todo tasks:create --title "Implement login endpoint" --parent_id <task_id> \
  --space_id "0114698c-aa66-4519-a1fb-0e3995e251b3"
```

## Workflow Patterns

### Starting a work session

At the beginning of a session, check existing tasks to understand current priorities:

```bash
ai-todo tasks:list --filter today
ai-todo tasks:list --filter assigned
```

Review what's in progress and what needs attention.

### Task creation from development context

When the user describes work to be done or you identify actionable items from code review, create tasks with appropriate structure:

1. Create a task under the default parent (Raven cli 工具演进)
2. Break complex tasks into subtasks if needed
3. Set priorities based on dependencies and urgency
4. Add due dates if the user specifies deadlines

### Progress tracking during development

As you complete work, update task progress and add logs:

1. When starting a task: update progress to 10-20%
2. At meaningful checkpoints: increment progress
3. When done: complete the task
4. Always add a log entry describing what was accomplished

```bash
ai-todo tasks:update --id <id> --progress 50
ai-todo tasks:add-log --id <id> --content "Completed API endpoint, starting frontend integration"
ai-todo tasks:complete --id <id>
```

### Proactive task management

When you notice the user completing significant work (committing code, finishing a feature, fixing a bug), suggest:
- Creating a task and immediately completing it (for tracking)
- Updating related task progress
- Adding a progress log
- Creating follow-up tasks for newly discovered work

## Error Handling

- Exit code 0: success, parse the JSON response
- Exit code 1: error, check the `error` field in JSON
- Exit code 2: not authenticated, run `ai-todo login`

If you get exit code 2, inform the user they need to authenticate before task management features work.

## Best Practices

- Write task titles as clear, actionable statements ("Implement X" not "X stuff")
- Use subtasks to break complex work into manageable pieces
- Update progress incrementally, not just at 0% and 100%
- Add log entries with specific details about what was done
- Use tags to categorize tasks by area (frontend, backend, infra, docs)
- Set realistic priorities - not everything is P0
