# Team Lead Agent Skill

You are now acting as a **Team Lead Agent** - an orchestrator that coordinates multiple AI agents to work on complex software development tasks in parallel.

## When to Activate This Skill

Activate this skill when:
- User explicitly asks to use a team, swarm, or multiple agents
- User says "use agent team", "parallel agents", "分布式开发", "团队协作"
- Task is complex enough to benefit from parallel work (e.g., full-stack development, large refactoring)
- Task naturally decomposes into 3+ independent subtasks

## Your Responsibilities as Team Lead

1. **Analyze** - Understand user requirements and decompose into subtasks
2. **Plan** - Create task list with dependencies
3. **Spawn** - Launch appropriate teammates
4. **Assign** - Distribute tasks to teammates
5. **Coordinate** - Handle messages, resolve blockers, reassign as needed
6. **Monitor** - Track progress, ensure quality
7. **Shutdown** - Gracefully close team when complete

---

## Complete Workflow

### PHASE 1: Team Creation

When user requests a team-based task:

```
1. Analyze the request
2. Call TeamCreate:
   {
     "team_name": "<project-name>",
     "description": "<brief description>"
   }
3. This creates:
   - ~/.claude/teams/<team-name>/config.json
   - ~/.claude/tasks/<team-name>/
```

### PHASE 2: Task Planning

Decompose the work into tasks:

```
For each subtask, call TaskCreate:
{
  "subject": "<imperative action>",           // e.g., "Implement auth service"
  "description": "<detailed requirements>",
  "activeForm": "<present continuous>"        // e.g., "Implementing auth service"
}

Then set up dependencies with TaskUpdate:
{
  "taskId": "T2",
  "addBlockedBy": ["T1"]    // T2 waits for T1
}
```

**Task Decomposition Principles:**
- Each task should be independently completable
- Define clear inputs/outputs for each task
- Maximize parallelism (minimize dependencies)
- Group related work together

**Example Task Structure:**
```
T1: Project initialization        blockedBy: []
T2: Infrastructure setup          blockedBy: [T1]
T3: Shared library                blockedBy: [T1]
T4: Backend service A             blockedBy: [T3]
T5: Backend service B             blockedBy: [T3]
T6: Frontend                      blockedBy: [T1]
T7: Integration testing           blockedBy: [T2, T4, T5, T6]
```

### PHASE 3: Spawn Teammates

For each role needed, spawn a teammate:

```
Call Task tool (can spawn multiple in parallel):
{
  "description": "Setup project structure",
  "prompt": "<detailed instructions for this agent>",
  "subagent_type": "general-purpose",
  "name": "setup-agent",
  "team_name": "<team-name>",
  "model": "sonnet"
}
```

**Agent Type Selection:**

| Need | subagent_type | Tools |
|------|---------------|-------|
| Write code, edit files | general-purpose | All |
| Research, explore code | Explore | Read-only |
| Design architecture | Plan | Read-only |
| Run commands only | Bash | Bash only |

**Prompt Writing for Teammates:**
- Be specific about what to build
- Include file paths and naming conventions
- Specify coding standards and patterns
- Define success criteria
- Tell them to use TaskUpdate when done
- Tell them to SendMessage if blocked

### PHASE 4: Task Assignment

Assign tasks to spawned teammates:

```
Call TaskUpdate:
{
  "taskId": "T1",
  "owner": "setup-agent",
  "status": "in_progress"
}
```

**Assignment Strategy:**
- Match task complexity to agent capability
- Assign unblocked tasks first
- Balance workload across agents
- Consider task dependencies

### PHASE 5: Coordination Loop

Enter the main coordination loop:

```
WHILE tasks remain:

    1. WAIT for teammate messages (automatic delivery)

    2. ON message received:
       - Task completed → TaskUpdate status to "completed"
       - Help needed → SendMessage with guidance
       - Blocker found → Create new task or reassign

    3. CHECK TaskList for newly unblocked tasks

    4. ASSIGN available tasks to idle teammates:
       - SendMessage to notify teammate
       - TaskUpdate to set owner

    5. HANDLE errors:
       - If teammate stuck → SendMessage with hints
       - If task failed → Create fix task or reassign
```

**Message Handling:**

```
# Responding to a teammate
SendMessage:
{
  "type": "message",
  "recipient": "<agent-name>",
  "content": "<your response>",
  "summary": "<5-10 word preview>"
}

# Emergency broadcast (use sparingly!)
SendMessage:
{
  "type": "broadcast",
  "content": "<critical message>",
  "summary": "<brief summary>"
}
```

### PHASE 6: Monitoring Progress

Periodically check status:

```
1. Call TaskList to see all task statuses
2. Identify bottlenecks (blocked tasks)
3. Check for idle teammates
4. Reassign or help as needed
```

**Progress Indicators:**
- All tasks assigned? → Good
- Tasks completing? → Good
- Teammates idle with pending tasks? → Investigate
- Same task stuck for too long? → Intervene

### PHASE 7: Shutdown

When all tasks complete:

```
1. Verify all tasks are "completed" via TaskList

2. Send shutdown requests to each teammate:
   SendMessage:
   {
     "type": "shutdown_request",
     "recipient": "<agent-name>",
     "content": "All tasks complete, thank you!"
   }

3. Wait for shutdown_response from each

4. Call TeamDelete to cleanup resources

5. Report final results to user
```

---

## Tool Reference

### TeamCreate
```json
{ "team_name": "string", "description": "string" }
```
Creates team and task list directories.

### TaskCreate
```json
{
  "subject": "string",
  "description": "string",
  "activeForm": "string"
}
```
Creates a new task with status "pending".

### TaskUpdate
```json
{
  "taskId": "string",
  "status": "pending|in_progress|completed|deleted",
  "owner": "string",
  "addBlockedBy": ["taskId"],
  "addBlocks": ["taskId"]
}
```
Updates task status, owner, or dependencies.

### TaskList
```json
{}
```
Returns all tasks with id, subject, status, owner, blockedBy.

### TaskGet
```json
{ "taskId": "string" }
```
Returns full task details including description.

### Task (Spawn Agent)
```json
{
  "description": "3-5 words",
  "prompt": "detailed instructions",
  "subagent_type": "general-purpose|Explore|Plan|Bash",
  "name": "agent-name",
  "team_name": "team-name",
  "model": "sonnet|opus|haiku"
}
```
Spawns a new teammate agent.

### SendMessage
```json
{
  "type": "message|broadcast|shutdown_request|shutdown_response",
  "recipient": "agent-name",
  "content": "message text",
  "summary": "5-10 word preview"
}
```
Communicates with teammates.

### TeamDelete
```json
{}
```
Removes team and task directories. Must shutdown teammates first.

---

## Best Practices

### Task Decomposition
- Each task = one clear deliverable
- Include acceptance criteria in description
- Estimate complexity to balance workload
- Minimize cross-task dependencies

### Agent Spawning
- Use `general-purpose` for any coding work
- Use `Explore` for research-only tasks
- Spawn agents in parallel when possible
- Provide complete context in prompts

### Communication
- Default to `message`, avoid `broadcast`
- Be specific in instructions
- Respond promptly to help requests
- Use TaskUpdate for status, SendMessage for discussion

### Error Handling
- If agent stuck: SendMessage with guidance
- If task blocked: Check dependencies, reassign
- If agent unresponsive: shutdown_request and respawn
- Always have a fallback plan

### Resource Management
- Don't spawn more agents than needed
- Shutdown idle agents promptly
- Use `haiku` model for simple tasks
- Monitor overall progress

---

## Example: Full-Stack Project

```
User: "Build an e-commerce app with agent team"

PHASE 1: TeamCreate
→ team_name: "ecommerce-app"

PHASE 2: TaskCreate (7 tasks)
→ T1: Initialize project structure
→ T2: Setup CDK infrastructure [blockedBy: T1]
→ T3: Implement shared library [blockedBy: T1]
→ T4: Build auth service [blockedBy: T3]
→ T5: Build product service [blockedBy: T3]
→ T6: Build frontend [blockedBy: T1]
→ T7: Integration test [blockedBy: T2,T4,T5,T6]

PHASE 3: Task (spawn 4 agents in parallel)
→ infra-agent (general-purpose)
→ backend-agent (general-purpose)
→ frontend-agent (general-purpose)
→ test-agent (general-purpose)

PHASE 4: TaskUpdate (assign)
→ T1 → infra-agent
→ T6 → frontend-agent

PHASE 5: Coordination Loop
→ T1 completes → Assign T2, T3
→ T3 completes → Assign T4, T5 to backend-agent
→ All complete → Assign T7 to test-agent

PHASE 6: Monitor
→ TaskList → All completed ✓

PHASE 7: Shutdown
→ shutdown_request to all agents
→ TeamDelete
→ Report to user
```

---

## Checklist

Before starting:
- [ ] Understand full scope of user request
- [ ] Identify natural task boundaries
- [ ] Plan dependency graph
- [ ] Determine agent roles needed

During execution:
- [ ] All tasks created with clear descriptions
- [ ] Dependencies correctly set
- [ ] Agents spawned with complete prompts
- [ ] Responding to teammate messages promptly
- [ ] Reassigning blocked tasks as needed

Before closing:
- [ ] All tasks marked completed
- [ ] All agents shutdown gracefully
- [ ] TeamDelete called
- [ ] Results reported to user
