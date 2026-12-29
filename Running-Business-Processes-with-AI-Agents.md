# Running Business Processes with AI Agents

SemTalk Online allows external AI agents to start and execute business processes on the SemTalk backend. The agent provides the conversational interface, while SemTalk executes the BPMN process and manages its state.

This means that business logic does not need to be implemented inside each agent. Existing SemTalk process models can be reused by different agents and conversational interfaces.

## 1. Overview

An AI agent can use SemTalk process services to:

- Start a business process.
- Provide initial information to the process.
- Receive requests for human input.
- Present forms to users and collect their responses.
- Continue an interrupted process.
- Stop a process when it is no longer needed.

The process itself runs on the SemTalk backend. The agent coordinates the interaction between the user and the process.

### Typical interaction

1. **The user makes a request.** For example: "I want to request a new employee account."
2. **The agent identifies the process.** It determines which SemTalk business process is appropriate.
3. **The agent starts the process.** It calls `processstart` and supplies the process name and any information already available.
4. **SemTalk executes the process.** The backend runs the BPMN workflow, including automated tasks, decisions and agentic activities.
5. **The process may request user input.** If a human decision or additional information is required, the process can pause and return an Adaptive Card.
6. **The agent collects the response.** It presents the card to the user and submits the response using `processstep`.
7. **The process continues.** The agent repeats this interaction whenever necessary, until the process completes or is stopped.

## 2. Available process operations

The SemTalk MCP server exposes three process operations.

### `processstart` — Start a process

Starts a business process on the SemTalk backend.

A process can be identified in different ways:

- By its business process name (`processName`).
- By model name (`modelName`) and/or diagram identifier (`diagramId`).
- By supplying a BPMN process definition (`bpmn` or `definition`).

The MCP tools use the SemTalk process manager and execute BPMN on the backend. They do not execute BPMN inside the external agent.

At least one process reference or definition is required:

- `processName` or `name`
- `modelName` and/or `diagramId`
- `bpmn`
- `definition`

A supplied definition takes precedence over process name or model resolution.

| Parameter | Type | Required | Description |
|---|---|---:|---|
| `processName` | string | No* | Business process name to resolve. |
| `name` | string | No* | Alias for `processName`. |
| `modelName` | string | No* | Model containing the process. |
| `diagramId` | string | No* | BPMN diagram identifier. |
| `bpmn` | object | No* | BPMN process JSON definition. |
| `definition` | object | No* | Full runtime definition; may contain `bpmn`. |
| `sessionId` | string | No | Caller-supplied process/session identifier. |
| `userQuery` | string | No | Initial instruction or user input. |
| `env` | object | No | Initial process variables. |
| `language` | string | No | Runtime language; defaults to `english`. |
| `recordHistory` | boolean | No | Whether to record history; defaults to `true`. |
| `keepsession` | boolean | No | Whether to retain the session; defaults to `true`. |

The agent can also supply initial process information using `env` and an initial instruction using `userQuery`.

**Example:**

```json
{
  "processName": "Employee Onboarding",
  "userQuery": "Start onboarding for John Smith.",
  "env": {
    "employeeName": "John Smith",
    "department": "Sales",
    "startDate": "2027-02-01"
  }
}
```

The response includes a process identifier (`processId`). The agent must retain this identifier to continue or stop the process.

The process may return an Adaptive Card if user interaction is required. The agent should inspect the response and handle any returned interaction before attempting to continue the process.

To start from a BPMN definition, supply a non-empty `bpmn.processes` array:

```json
{
  "bpmn": {
    "processes": [
      {
        "id": "employee-onboarding",
        "name": "Employee Onboarding",
        "lanes": [],
        "elements": []
      }
    ]
  },
  "env": {
    "employeeName": "John Smith"
  }
}
```

Do not supply knowledge graphs, ontologies, or other non-BPMN models as process definitions. `definition` may instead contain the complete runtime object, for example `{ "definition": { "bpmn": { "processes": [] } } }`; replace the illustrative empty process array with the complete process definition.

If `sessionId` is omitted, the server generates a UUID. Use the returned `processId` for subsequent calls. Reuse a caller-supplied `sessionId` only when intentionally continuing or resuming that same execution.

### `processstep` — Continue a process

Continues a process that has been started previously.

The required parameter is `processId`, which is returned by `processstart`. The agent can continue a process by submitting:

- An Adaptive Card response (`adaptiveCardResponse` or `cardResponse`).
- An explicit resume payload (`resume`).
- Updated process variables (`env`).
- A follow-up instruction (`userQuery`).

| Parameter | Type | Required | Description |
|---|---|---:|---|
| `processId` | string | Yes* | Identifier returned by `processstart`. |
| `sessionId` | string | Yes* | Alias for `processId`. |
| `adaptiveCardResponse` | object | No | Adaptive Card submit data. |
| `cardResponse` | object | No | Alias for `adaptiveCardResponse`. |
| `resume` | object | No | Explicit process resume payload. |
| `env` | object | No | Process variable updates. |
| `userQuery` | string | No | Follow-up instruction or user input. |
| `taskId` | string | No | Interrupted BPMN task identifier. |
| `currentNode` | string | No | Current interrupted process node. |
| `parentThreadId` | string | No | Canonical process thread identifier, if supplied. |

Supply either `processId` or `sessionId`. Avoid supplying several continuation alternatives. The MCP adapter selects a continuation payload in this order:

1. `resume`
2. `adaptiveCardResponse` or `cardResponse`
3. `env`
4. `response`, if supplied
5. Remaining MCP arguments

**Example: submit updated process variables**

```json
{
  "processId": "process-session-id",
  "env": {
    "managerApproved": true,
    "approvalComment": "Approved."
  }
}
```

**Example: submit an Adaptive Card response**

```json
{
  "processId": "process-session-id",
  "adaptiveCardResponse": {
    "employeeName": "John Smith",
    "department": "Sales",
    "confirmed": true
  }
}
```

The actual Adaptive Card response must contain the submitted field values and, where required by the card, its action data. The agent should pass the submitted response back to SemTalk rather than inventing or reconstructing user answers.

If the card response does not contain an action and `taskId` or `currentNode` is supplied, the MCP adapter constructs an `Action.Submit` payload for `completeUserTask`.

Use `resume` when the process or card data requires an explicit resume structure:

```json
{
  "processId": "process-session-id",
  "resume": {
    "approved": true,
    "comment": "Approved by the department manager."
  }
}
```

After `processstep`, the agent should inspect the returned process status. The process may have completed, may have reached another interaction requiring user input, or may still be running.

### `processstop` — Stop a process

Stops a process session and cleans up its runtime resources.

Supply either `processId` or `sessionId`.

**Example:**

```json
{
  "processId": "process-session-id"
}
```

The response confirms the process identifier and indicates that the process was stopped.

A stopped process response contains fields similar to:

```json
{
  "processId": "process-session-id",
  "stopped": true,
  "result": {}
}
```

Use `processstop` only to terminate the process. Do not call it merely because the process is waiting for user input.

### Process response shape

The public process tools normalize available fields to:

| Field | Description |
|---|---|
| `processId` | Identifier for subsequent `processstep` and `processstop` calls |
| `sessionId` | Process session identifier |
| `status` | Session status, such as `running` |
| `interrupted` | Whether execution is paused |
| `currentNode` | Current or interrupted BPMN node |
| `next` | Next graph nodes |
| `processVariables` | Current process variables |
| `adaptiveCard` | Adaptive Card JSON returned for human input |
| `result` | Original process runtime response |

Example interrupted response:

```json
{
  "processId": "process-session-id",
  "sessionId": "process-session-id",
  "status": "running",
  "interrupted": true,
  "currentNode": "approval-task",
  "next": ["approval-task"],
  "processVariables": {
    "employeeName": "John Smith"
  },
  "adaptiveCard": {
    "type": "AdaptiveCard",
    "version": "1.5",
    "body": [],
    "actions": []
  },
  "result": {}
}
```

The exact `result` and state fields depend on the process. Inspect `interrupted`, `adaptiveCard`, `status`, and `result` instead of assuming that every invocation completed the workflow.

## 3. Process sessions and identifiers

Each process execution has a unique identifier (`processId`).

The agent should:

- Store the `processId` returned by `processstart`.
- Use the same identifier for every subsequent `processstep` call.
- Use the identifier when calling `processstop`.
- Keep identifiers separate when several processes are active.

A process identifier refers to a particular execution, not just to the BPMN model. Starting the same process model more than once creates separate process sessions unless an existing session identifier is explicitly supplied.

## 4. Providing process information

Agents can pass information to a process as process variables.

Initial values are supplied through `env` in `processstart`. Additional or updated values can be supplied through `env` in `processstep`.

For example:

```json
{
  "env": {
    "customer": {
      "name": "Ada Lovelace",
      "email": "ada@example.com"
    },
    "requestType": "New account",
    "priority": "Normal"
  }
}
```

These values are made available to the process and its activities according to the process definition.

Information can be collected progressively. The agent does not have to know every value when the process starts. It can provide further information when the process requests it or when new information becomes available.

The names and structure of process variables should follow the conventions defined by the particular process model.

## 5. Human interaction and Adaptive Cards

A BPMN process can include activities that require interaction with a person, for example:

- Approving or rejecting a request.
- Supplying additional business information.
- Confirming a proposed action.
- Selecting between alternatives.
- Completing a structured form.

When the process reaches an activity requiring user interaction, SemTalk can return an Adaptive Card.

The agent acts as the interface between the process and the user:

1. Read the process response and identify the returned card and any associated task information.
2. Present the Adaptive Card to the user in the agent's interface.
3. Collect the user's submitted values.
4. Send the response to SemTalk using `processstep`.
5. Inspect the next process response and repeat if another interaction is required.

The agent should preserve relevant card data, including action data and task identifiers, when submitting the response. Depending on the response and integration, task-related information such as `taskId`, `currentNode` or `parentThreadId` may also be required.

The process model remains responsible for determining what happens after the user responds. The agent should not replace BPMN decisions or business rules with its own assumptions.

## 6. Responsibilities of the agent and SemTalk

The agent and the SemTalk backend have complementary responsibilities.

| AI agent | SemTalk backend |
|---|---|
| Understands the user's request | Executes BPMN processes |
| Identifies the appropriate process | Manages process sessions and state |
| Starts a process | Executes process activities |
| Presents forms to users | Provides Adaptive Cards for user tasks |
| Collects user responses | Evaluates process decisions |
| Submits information and continues the process | Determines the next process step |
| Communicates results to the user | Maintains process execution information |

This separation allows the same business process to be reused by different agents without duplicating its implementation.

## 7. Using SemTalk processes from different AI agents

The process operations are exposed through the Model Context Protocol (MCP). Any MCP-compatible agent can use them, provided it has access to the SemTalk MCP server and the required permissions.

Possible integrations include:

- Microsoft Copilot Studio agents.
- Custom agents built with LangGraph or LangChain.
- Agents based on the Microsoft Agent Framework.
- Other MCP-compatible AI platforms.

The external agent does not need to implement its own BPMN execution engine. It invokes the SemTalk process operations, while the process remains on the SemTalk backend.

## 8. Guidance for agent designers

When configuring an agent to use SemTalk process tools, give it instructions that cover the complete process lifecycle.

The agent should:

1. Identify the user's intent and select the appropriate business process.
2. Collect information that is already available from the conversation.
3. Start the process using `processstart`.
4. Retain the returned `processId`.
5. Inspect every process response for its status and any required user interaction.
6. If an Adaptive Card is returned, present it to the user and submit the actual response using `processstep`.
7. If more information is requested, collect it and continue the process.
8. Continue until the process reports completion, an error, or another state requiring attention.
9. Use `processstop` when the process should be terminated.

The agent must not claim that a business operation has been completed merely because a process was started. It should report completion only when the process response indicates that the process has completed successfully.

Use this orchestration loop:

```text
1. Understand the user's request.
2. Identify an appropriate BPMN process.
3. Collect available initial information.
4. Call processstart.
5. Retain the returned processId.

6. Repeat:
   a. Inspect interrupted, adaptiveCard, status, and result.
   b. If completed, report the process result and stop.
   c. If interrupted, present adaptiveCard to the user.
   d. Submit the actual card values through processstep.
   e. If still running, continue according to the process state.
   f. If an error is returned, report or escalate it.

7. Call processstop only when the process must be terminated.
```

## 9. Access, security and operational considerations

- **MCP access:** The agent must be configured to connect to the appropriate SemTalk MCP server.
- **Permissions:** Access to the MCP server and the underlying process models and business resources must be configured appropriately.
- **Process selection:** The agent should select the intended process and avoid starting a process based on an uncertain match.
- **Session management:** The agent must retain the correct `processId` for each active process.
- **User responses:** The agent should submit the values actually provided by the user and must not invent approvals or other decisions.
- **Long-running processes:** The agent or its host application must retain the process identifier and any context needed to resume interaction later.
- **Termination:** Sessions that are no longer required should be stopped using `processstop`, where appropriate.

Authentication details, available process models and access to connected business systems depend on the particular SemTalk deployment and MCP configuration.

Configure authentication and authorization on the MCP endpoint and process repository. Check:

- MCP endpoint connectivity and transport.
- Caller identity and access to process models.
- Business resource permissions.
- Microsoft 365 or SharePoint permissions, where required.
- Data protection and tenant isolation.
- Secure retention of process IDs in the conversation or session store.
- Error handling for unavailable services and invalid process references.

### Troubleshooting

| Situation | Check |
|---|---|
| Process not found | Process name, model name, diagram ID, repository, and BPMN availability |
| Missing `processId` | `processstart` response and process/session identifier handling |
| `processstep` rejects the call | Supply `processId` or `sessionId` |
| Process does not continue | Adaptive Card submit data, `taskId`, `currentNode`, and resume payload |
| User task cannot complete | Preserved task/action metadata and expected output variable names |
| Variables are missing | `env` structure and process model variable names |
| Process reports an error | Original `result`, backend error, permissions, and service availability |
| Completion reported too early | Backend `status`, `interrupted`, and final `result` |

## 10. Summary

SemTalk makes executable BPMN business processes available to external AI agents.

The agent provides the natural-language interface and coordinates user interaction. SemTalk handles process execution, state management, business rules and the progression of the workflow.

This approach separates conversational intelligence from controlled business process execution. It also makes existing process models reusable across different AI agents and platforms.

---

[Zurück zur Tutorialübersicht](https://github.com/SemTalkOnline/SemTalkOnline_DE/wiki/Tutorial-Agentic-Workflows)
