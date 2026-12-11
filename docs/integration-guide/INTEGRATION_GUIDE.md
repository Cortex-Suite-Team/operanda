# Operanda Integration Guide

**Version 0.1.22 · REST API v1 · English**

Operanda can be integrated with external applications and software executors through its authenticated HTTP API. Use it to issue assignments, launch published business processes, receive work, return results and subscribe to task events.

This guide covers the implemented API of version 0.1.22. It does not require Cortex Suite. Native Cortex digital-worker integration and its deployment procedure are outside the scope of this edition.

For installation and accounts, see the [Administration Guide](../admin-guide/ADMINISTRATION_GUIDE.md). For positions, assignment authority and process design, see the [User Guide](../user-guide/USER_GUIDE.md).

## Contents

- [Connect to Operanda](#connect-to-operanda)
- [Discover your organization and actors](#discover-your-organization-and-actors)
- [Import people and appointments](#import-people-and-appointments)
- [Create and execute a direct assignment](#create-and-execute-a-direct-assignment)
- [Launch and execute a business process](#launch-and-execute-a-business-process)
- [Read tasks and exchange files](#read-tasks-and-exchange-files)
- [Use webhooks and events](#use-webhooks-and-events)
- [Handle errors and retries](#handle-errors-and-retries)
- [Integrate a software executor](#integrate-a-software-executor)

## Connect to Operanda

The base URL is your installed instance, for example `https://operanda.example.com/api/v1`. Use HTTPS and verify the server certificate.

Your instance provides the OpenAPI schema at `/api/v1/schema/` and interactive API documentation at `/api/v1/docs/`. For the task and organization API requests below, authenticate as described in this guide. The schema validates without errors or warnings and describes the routes; this guide supplies the operation-specific command payloads, which are not fully enumerated by the generic command-envelope schema.

### Create an API key

An API key belongs to a User account. Create a dedicated, active account for each external application or software executor where practical. Assign it only the relevant organization permissions and working positions. A key is not an organization administrator, a position or a system-wide service credential.

In 0.1.22, key provisioning requires an administrator with server access; there is no key-management screen or public issuance endpoint in the instance console.

From the existing deployment directory, open an administrative Django shell:

```sh
docker compose -f compose.prod.yaml --env-file prod.env exec app python manage.py shell
```

Create a key for an existing active account, using its exact username (not its email address):

```python
from accounts.models import User, UserAPIKey

user = User.objects.get(
    username="integration-account",
    is_active=True,
    provisional_organization__isnull=True,
)
key, token = UserAPIKey.objects.create_key(
    name="Customer system integration",
    user=user,
)
print(key.prefix)
print(token)
```

Run this only in a protected administrative session. Copy the token into your application's secret store immediately; the full token is not available for retrieval later. Record the key prefix separately for revocation. Do not put the token in source code, URLs, screenshots, logs or support tickets.

To revoke a key, in the same administrative shell identify the exact account and key prefix:

```python
key = UserAPIKey.objects.get(
    user__username="integration-account",
    prefix="REPLACE_WITH_KEY_PREFIX",
)
key.revoked = True
key.save(update_fields=["revoked"])
```

To rotate a credential, create its replacement, switch the integration to it, verify access and revoke the previous key. Blocked accounts, revoked keys and expired keys cannot authenticate.

### Authenticate requests

Use the exact header format:

```http
Authorization: Api-Key YOUR_API_KEY
Content-Type: application/json
```

For example, from a shell with the token securely supplied in the environment:

```sh
BASE=https://operanda.example.com/api/v1
curl --fail-with-body -sS \
  -H "Authorization: Api-Key $OPERANDA_API_KEY" \
  "$BASE/bootstrap/"
```

The user identified by the key must actually hold the permissions or active executor appointment used by the request. System administrator access does not substitute for organization permissions or an appointment.

### Send a command

Most mutating API requests use the same JSON envelope:

```json
{
  "command_id": "47ad0aae-1eb6-4b4b-9c02-6b33400ab001",
  "data": {
    "actor_id": "a32d1821-2720-42c8-b1c2-ef03090bd002"
  }
}
```

Generate a new UUID for every new logical command. Keep the original UUID and identical payload when retrying an uncertain delivery. Do not reuse the example UUID for separate commands.

For task operations, include the latest task `revision` and, when required, the current `execution_id`. Do not modify a task by directly writing its status, current state or executor.

## Discover your organization and actors

First call `GET /bootstrap/`. The response contains organizations accessible to the authenticated account, their IDs, permissions and the account's own active executor appointments under `organizations[].executors`.

The key identifiers are:

| Identifier | Meaning |
| --- | --- |
| Organization ID | The company or organizational scope |
| User ID | The login account identified by the API key |
| Position ID | The organizational role |
| Actor ID | The Executor ID of the current user's appointment to a position |
| Task ID | The work item; unchanged as it moves between stages |
| Execution ID | The current running attempt; changes on a new start |
| Version ID | The published process version used by the task |

Use the **Executor ID**, not the User ID or Position ID, as `actor_id`. One account may hold several appointments; choose the appropriate one explicitly.

Useful discovery endpoints (paths relative to `/api/v1`):

| Request | Purpose |
| --- | --- |
| GET /bootstrap/ | Own organizations, permissions and appointments |
| GET /organizations/{org}/directory/?actor_id={actor} | Organization directory, position and executor IDs, subject to access |
| GET /organizations/{org}/direct-tasks/ | Allowed direct-assignment recipients for each of your own active appointments |
| GET /organizations/{org}/launches/?actor_id={actor} | Published manual process triggers available to that actor, launch schema and initial-stage candidates |

The direct-tasks response has an `actors` mapping: each issuing Executor ID maps to a list of eligible assignee Executor IDs. Use this mapping rather than guessing who can receive a direct assignment. The server checks authority again at creation.

## Import people and appointments

An account with Administration permission in the organization can prepare people on positions in bulk: `/organizations/{org}/executor-import/`. Import creates prepared people and their appointments, never accounts, invitations or emails; invitations are sent later from **Users** in the main application.

1. `GET /organizations/{org}/executor-import/?filetype=xlsx` returns a template with this organization's positions; without `filetype=xlsx` it returns CSV with the header `email,executor_name,position_id` (UTF-8, comma separator). `email` may be empty; `position_id` is a position UUID of this organization.
2. Preview: `POST` the file as `multipart/form-data` in the field `file` (CSV or XLSX, at most 1 MiB and 500 rows). Nothing is written. The response contains `rows`, a per-row `results` list (`ready`, `update`, `duplicate` or `invalid` with an `error`), and a signed `token` valid for 30 minutes.
3. Confirm: `POST` a JSON command `{"command_id": "<new UUID>", "data": {"rows": <rows from the preview>, "token": "<token>"}}`. The server checks the rows again under the organization lock and either applies all of them or none (`import_invalid_rows`). The response lists `results` with `added`, `awaiting`, `updated` or `duplicate` per row.

Changed rows or an expired token are rejected with `import_preview_expired`; preview again. The exact request and response schemas are in `/api/v1/schema/` (operations `executor_import_template` and `executor_import`).

## Create and execute a direct assignment

A direct assignment is personal work issued by an authorized manager to an assignee. It needs a name, meaningful content and the assignee. No process or trigger needs to be created first.

### 1. Issue the assignment

POST `/organizations/{org}/direct-tasks/` with an envelope containing the following data (substitute actual UUIDs):

```json
{
  "actor_id": "a32d1821-2720-42c8-b1c2-ef03090bd002",
  "assignee_id": "b2447351-35e2-4701-a6ac-07c2d0c65003",
  "name": "Prepare a customer proposal",
  "description": "Prepare the proposal and attach the final document.",
  "criteria": ["Price agreed", "Document attached"],
  "priority": 2
}
```

The name (up to 200 characters), description (up to 20,000 characters, nonblank) and assignee are required. The optional criteria are an array of up to 50 strings, each up to 500 characters. Priority is 1 = Low, 2 = Normal (default), 3 = High. Optional fields also include `deadline` (ISO 8601 with an explicit timezone offset, or null) and `parent_id`.

The legacy Initiative trigger also requires nonblank description in 0.1.22. New integrations should use direct-tasks instead.

A successful response is a task summary including its `id`, `revision` and `status`. It does not mean the assignee has started work.

### 2. Work on the assignment

Use the assignee's own API key and actor ID. Read the task:

```text
GET /tasks/{task}/?actor_id={assignee_actor}
```

The `brief` object contains the description, criteria with stable IDs and checked states, result, file groups, history and role-specific capability flags. Respect these flags; the server remains authoritative.

All operations below are POST requests to `/tasks/{task}/{operation}/` with the standard command envelope. Every row requires the acting `actor_id` and current `revision`, in addition to the listed fields.

| Operation | Actor and extra data |
| --- | --- |
| start | Assignee in Backlog; no extra fields |
| progress | Working assignee; result (optional), done (complete list of checked criterion IDs) |
| submit | Working assignee; execution_id, nonblank result, done |
| decide | Current reviewer; decision = accept or return, comment required for return |
| brief | Initiator; changed name, description, criteria, priority, deadline or remove_files (material file IDs); new materials can be uploaded using multipart |
| reassign | Authorized manager; target_id (new Executor ID) |
| cancel | Authorized initiator or administrative return recipient; optional comment |

Use `brief.criteria[].id` in the `done` list. It is the full set of checked criteria, not a delta; an omitted list defaults to empty. Do not send criterion text in place of its ID. Submission is allowed with unchecked criteria; acceptance remains a management decision.

To edit requirements, send `criteria` as a full list of objects with `text` and the existing `id` for retained items. New items omit the ID. Changing a criterion's text resets its mark; unchanged items keep theirs. Omit `criteria` entirely if not editing that list. Requirements cannot be changed during review or after closure.

On submission the task moves to review. The reviewer can accept or return it using `decide` without a separate start command for a queued review; the server still checks WIP. Returning requires a reason. On acceptance the task closes. The same task ID is retained, and previous submissions and decisions remain in its history.

### 3. Complete example in Python

This example uses the Python standard library and two accounts in a test organization. The manager must be allowed to assign work to the worker; both must have free WIP capacity. Set the environment variables named below with real IDs and securely supplied API keys. Run once for a new test assignment, not as a recurring job.

```python
import json
import os
from uuid import uuid4
from urllib.request import Request, urlopen

base = os.environ["OPERANDA_BASE"].rstrip("/")  # includes /api/v1
org = os.environ["OPERANDA_ORG"]
manager = os.environ["MANAGER_ACTOR"]
worker = os.environ["WORKER_ACTOR"]
manager_key = os.environ["MANAGER_KEY"]
worker_key = os.environ["WORKER_KEY"]

def request(key, path, data=None, command_id=None):
    body = None
    if data is not None:
        body = json.dumps({
            "command_id": command_id or str(uuid4()),
            "data": data,
        }).encode("utf-8")
    req = Request(
        base + path,
        data=body,
        headers={
            "Authorization": "Api-Key " + key,
            "Content-Type": "application/json",
        },
    )
    with urlopen(req, timeout=30) as response:
        return json.load(response)

def action(key, actor, task, operation, **fields):
    return request(key, f"/tasks/{task['id']}/{operation}/", {
        "actor_id": actor,
        "revision": task["revision"],
        **fields,
    })

task = request(manager_key, f"/organizations/{org}/direct-tasks/", {
    "actor_id": manager,
    "assignee_id": worker,
    "name": "Check customer record",
    "description": "Confirm that the customer reference exists.",
    "criteria": ["Customer reference checked"],
})

task = action(worker_key, worker, task, "start")
detail = request(worker_key, f"/tasks/{task['id']}/?actor_id={worker}")

# Example only: mark this criterion after performing the real check.
# Do not manufacture a result in a production integration.
checked = [c["id"] for c in detail["brief"]["criteria"]]
task = action(worker_key, worker, detail, "submit",
              execution_id=detail["execution_id"],
              result="Customer reference checked in the test fixture.",
              done=checked)

# Example only: the manager's decision is explicitly supplied.
# In a real integration, obtain the authorized acceptance decision.
task = request(manager_key, f"/tasks/{task['id']}/?actor_id={manager}")
task = action(manager_key, manager, task, "decide", decision="accept")
print(task["id"], task["status"])  # status 4 = Done
```

The example demonstrates the request sequence; it is not a production retry engine. In production, persist command UUIDs and their payloads before sending, and reconcile uncertain responses before proceeding. The example does not replace a manager's judgment with an automatic acceptance policy.

## Launch and execute a business process

Business processes are defined and published in Process Designer. Integrations use the actual published trigger ID, not the process name or a draft version.

### Launch

Read `GET /organizations/{org}/launches/?actor_id={actor}` to obtain allowed manual triggers, their field schema and `initial_targets`. Then POST `/triggers/{trigger}/invoke/`.

Example data for a process with a directly assigned initial stage:

```json
{
  "actor_id": "a32d1821-2720-42c8-b1c2-ef03090bd002",
  "name": "Customer enquiry",
  "values": {
    "customer_name": "Example Company"
  },
  "stage_assignment": "choose",
  "direct_executor_id": "b2447351-35e2-4701-a6ac-07c2d0c65003"
}
```

The values are examples: use the selected process's actual attribute names and types. The optional `assignee_id` identifies the task responsible when the process needs one; it is not the same as the current stage executor.

Allocation is 1 = Direct, 2 = Pool, 3 = Automatic. When a directly allocated position stage needs a person, use a candidate from the actual target stage. Do not provide a person for a Pool or Automatic position stage merely because the position has employees. The process and its position determine allocation unless an allowed override is supplied.

Use `stage_assignment: "choose"` with the selected `direct_executor_id` when confirming a Direct stage choice. If there are no candidates, use `stage_assignment: "wait"` without an executor ID to confirm waiting, subject to server validation. Headless clients may omit this confirmation contract; a Direct stage without a bound or explicit executor can wait for assignment. Such a task is not pullable Pool work.

To make the first stage available only after a period ("start no earlier than in", since 0.1.22), add `available_after`: a whole number of seconds from 0 to 31 622 400 (366 days). The server sets the stage's `available_at` to the moment of launch plus this period; after that the task behaves exactly like one returned to the Pool with `available_at` (see [Execute a process stage](#execute-a-process-stage) below). It is allowed only when the first stage the launch actually enters is a working stage with effective Pool allocation (`initial_targets[].allocation` = 2, or `allocation: 2` supplied); do not combine it with `direct_executor_id`. A negative, fractional, non-numeric or larger value is rejected with `invalid_available_after`; a Direct, Automatic, initiator or final first stage and a direct assignment are rejected with `available_at_requires_pool_stage`. No task is created on a rejection. `0`, `null` or omission keeps the previous behaviour. A retry with the same `command_id` returns the original task and does not recount the moment.

If a 409 response indicates a changed target or missing stage executor, read the returned `stage` information, refresh the task or launch metadata and select a valid candidate. Do not reuse the stale choice.

### Execute a process stage

1. Read the task detail using the current executor's actor ID.
2. If the task is in the executor's Backlog, POST its `start` command. For shared Pool work, POST `/organizations/{org}/pull/` with `actor_id` instead. Pull chooses an eligible task and starts it atomically; the personal Backlog must be empty and WIP capacity available.
3. Follow the returned instruction and form schema. Only write permitted attributes, using their actual names.
4. POST `/tasks/{task}/complete/` with actor_id, current revision, execution_id and the values or outcome needed by this stage.

For a stage with a single permitted route to Final, example completion data is:

```json
{
  "actor_id": "b2447351-35e2-4701-a6ac-07c2d0c65003",
  "revision": 3,
  "execution_id": "a7d82082-7e01-45f9-bc9a-ad0b60b62004",
  "values": {
    "approved": true
  }
}
```

If routing requires an explicit choice, supply a current allowed `transition_id`. For a next Direct position stage, also supply the appropriate `direct_executor_id` and stage_assignment confirmation. The task detail's `transitions[].stage` describes candidate targets. Server-side conditions are evaluated with submitted values, so the actual target may change.

To return the work to a Pool from a given moment ("do not start before", since 0.1.21), add `available_at` to `complete`: an ISO 8601 date-time with an explicit offset, for example `"2026-12-15T10:00:00+03:00"`. It is allowed only for a normal completion of a business-process stage whose actual next stage is a working stage with effective Pool allocation (`transitions[].stage.allocation` = 2), including a transition back to the same stage. Do not combine it with `direct_executor_id`. A value without an offset or not a date-time is rejected with `invalid_available_at`; a final, Direct, Automatic or initiator stage, a business error and a direct assignment are rejected with `available_at_requires_pool_stage`. Nothing is saved on a rejection. A past or current moment means available at once; `null` or omission keeps the previous behaviour.

The value is stored in UTC and returned as `available_at` in task summaries and details. Until then Pull skips the task (`pool_empty` if nothing else is ready) and it cannot be moved into a personal Backlog (`task_not_available_yet`); redistributing it into the same Pool keeps the date. A successful Pull, any new stage entry (including event and timer transitions) and cancellation clear it; the `state.changed` history event (`TRANSITION`) and the Pull `ASSIGNED` event keep the date in `available_at`. No background job changes the task when the moment comes: the next Pull simply finds it. `available_at` is not a deadline and does not move `deadline` or `state_deadline`.

Use `values` to save intermediate process fields without completing a stage. Its payload accepts `values` (object) and `unset` (list of attribute names to clear). The same field cannot be both set and unset. Preserve the precision of decimal and large integer fields rather than coercing them to floating-point values.

The `fail` operation is for technical execution failure, requires execution_id and a nonempty comment, and follows the existing retry/assignment rules. It is not a negative business result. Use the normal or configured error route for business outcomes.

Tasks remain bound to their original published version. Read current metadata after publication when launching new work.

## Read tasks and exchange files

### Read work and history

| Request | Result |
| --- | --- |
| GET /organizations/{org}/tasks/?actor_id={actor}&view=my-tasks | Visible task summaries for work assigned to the actor |
| GET /organizations/{org}/tasks/?actor_id={actor}&view=my-orders | Tasks initiated by the actor |
| GET /organizations/{org}/tasks/?actor_id={actor}&view=my-organization | Tasks visible in the actor's organizational scope |
| GET /tasks/{task}/?actor_id={actor} | Detailed task, permitted values and actions |
| GET /tasks/{task}/history/?actor_id={actor} | Available attempts, events and file references |
| GET /organizations/{org}/notifications/?actor_id={actor} | Visible unread notifications (use unread=false to include read ones) |

Task lists and notifications use limit/offset pagination (default 50, maximum 100 per page). Follow `next` until null, while keeping the original authentication. Task lists also accept `scope=board` (closed work from the last seven days plus open work) or `scope=archive` (closed work, with optional filters).

The status codes are:

| Value | Meaning |
| --- | --- |
| 1 | Pool / awaiting allocation |
| 2 | Backlog |
| 3 | In progress |
| 4 | Done |
| 5 | Cancelled |

Under review is a projection of the current stage, not a sixth status. For direct assignments, use `brief.stage` and role flags; use `review` and `awaiting_assignment` when interpreting summaries. Do not assume every status 1 task is pullable: a Pool task with a future `available_at` cannot be pulled before that moment.

### Upload materials and results

Initial attachments can be included in direct-tasks or invoke using multipart/form-data: one `envelope` field containing the JSON command envelope, plus one or more repeated `files` fields. Initial direct-assignment attachments are assignment materials. Each file is limited to 10 MiB.

For an existing task, upload one file per request to `POST /tasks/{task}/files/` as multipart/form-data. This endpoint uses flat form fields rather than a JSON envelope:

```sh
curl --fail-with-body -sS \
  -H "Authorization: Api-Key $OPERANDA_API_KEY" \
  -F "command_id=$COMMAND_ID" \
  -F "actor_id=$ACTOR_ID" \
  -F "revision=$REVISION" \
  -F "file=@result.pdf" \
  "$BASE/tasks/$TASK_ID/files/"
```

Set COMMAND_ID to a new command UUID and REVISION to the task's current revision. The response includes the `file_id` and updated task summary. Use the returned revision for the next upload or mutation. Uploads by the working assignee of a direct assignment become result files. For a process FILE attribute, include the optional `attribute` field containing its actual name. Chat uploads use `context=chat` without an attribute.

To download a file linked to a task, use:

```sh
curl --fail-with-body -sS \
  -H "Authorization: Api-Key $OPERANDA_API_KEY" \
  "$BASE/tasks/$TASK_ID/files/$FILE_ID/?actor_id=$ACTOR_ID" \
  -o result.pdf
```

File access follows task and file permissions; a UUID alone is not a download credential. To retry an uncertain upload, retain the same command ID, revision and file bytes/metadata. Creating a new command after a lost response can create another attachment.

## Use webhooks and events

### Receive outbound task notifications

An account with Administration permission in the organization can configure a webhook through `POST /organizations/{org}/webhooks/`. Use the command envelope; the data object does not contain actor_id for this organization-administration operation.

Example configuration data:

```json
{
  "name": "Customer system",
  "url": "https://receiver.example.com/operanda/events",
  "events": ["task.created", "task.completed"],
  "secret": "REPLACE_WITH_A_RANDOM_SHARED_SECRET",
  "active": true
}
```

Generate a unique, random shared secret of at least 32 characters (maximum 512). Keep it on both sides. The production receiver must be a publicly routable HTTPS endpoint with a valid certificate; private or loopback destinations are rejected and redirects are not followed as successful deliveries.

Supported event types:

- task.created, executor.assigned, state.changed
- action.completed, task.completed, task.cancelled, task.overdue

The receiver gets a JSON object containing `version`, `id`, `type`, `occurred_at`, `organization_id`, `task_id` and `details`. Event details depend on the type; fetch the current task through the authorized API when further data is needed.

The request headers include:

```http
X-Operanda-Signature: sha256=HEX_DIGEST
X-Operanda-Event-Id: EVENT_UUID
X-Operanda-Version: 1
```

Verify HMAC-SHA256 over the **original raw request bytes**, not a parsed and re-serialized JSON object. Example verifier in Python:

```python
import hashlib
import hmac

def valid_signature(raw_body, supplied_header, secret):
    expected = "sha256=" + hmac.new(
        secret.encode("utf-8"), raw_body, hashlib.sha256
    ).hexdigest()
    return hmac.compare_digest(expected, supplied_header or "")
```

Reject invalid signatures before processing. Deduplicate using the event ID, scoped to the trusted sender/subscription, and return a 2xx response only after accepting the event durably. Do not assume strict delivery order or exactly-once delivery. Reconcile against current task state if an event arrives late.

Operanda records deliveries and retries failures, up to five attempts. Use `GET /organizations/{org}/webhooks/` to list configured webhooks, and `GET /organizations/{org}/webhooks/{webhook}/deliveries/` to inspect recent deliveries. The latter returns up to 100 records. To retry an exhausted, undelivered record after its retry time, POST the same deliveries endpoint with the command envelope and `data: {"delivery_id": "..."}`. The server schedules delivery again.

To update a configuration, POST the configuration fields including its `id`; omit secret to keep the stored secret. Set active to false to disable it. The secret is not returned by GET.

### Trigger work from an external system

A published Webhook trigger in a business process can be invoked through the same authenticated `/triggers/{trigger}/invoke/` endpoint. It is not an anonymous URL. Configure the trigger's allowed generator positions and explicit initiator in Process Designer. The caller must be authorized, and the configured initiator must remain eligible. Schedule triggers run through the server's scheduler; do not invoke them directly.

For an already running process with an Event transition, an authorized actor can POST `/tasks/{task}/event/` with a command envelope containing `actor_id`, `entry` (the current detail's state_entry UUID) and `event_name` (the configured name). A successful registration returns an event ID and sequence; it does not guarantee that the asynchronous transition has already occurred. Read task state to confirm the outcome.

## Handle errors and retries

| Response | What to do |
| --- | --- |
| 200 | Command accepted; use the returned task revision or identifier |
| 400 | Correct invalid fields, missing content or a required result |
| 401 | Check the key, expiration and account status |
| 403 | Check permissions, actor and allowed operation |
| 404 | Check the resource and actor; inaccessible resources may also return 404 |
| 409 | Inspect the conflict, refresh state, and decide whether a new command is appropriate |
| Timeout / connection loss / 5xx | Outcome may be unknown; reconcile or retry the identical command using its original ID |

Validation responses can contain field errors or a code; conflict responses can contain a code and additional data. Do not assume a single error-body format.

The command mechanism records successful operations by command UUID and request fingerprint. An identical replay can return the stored response, subject to current authorization. A different payload or operation with the same UUID can be rejected. A replay may also fail if the actor's access or assignment has since changed; do not interpret every rejected replay as proof that the original command failed.

On stale_task_revision or stale_execution, fetch the current task, confirm the current actor and attempt, review changed requirements, and only then create a new logical command. Never replace the revision on an old draft and resubmit it blindly. On wip_limit_reached or backlog_must_be_empty, wait for capacity or complete existing work rather than looping aggressively. On pool_empty, retry later; deferred Pool work becomes available at its `available_at`.

External side effects (payments, email or changes to another application) have their own failure and retry semantics. Use your own durable operation identifiers and verify their outcomes. Operanda command idempotency does not make an external action exactly-once.

## Integrate a software executor

An external program can perform work as an appointed Algorithm executor associated with its own active account. Create the account and appoint it in Organization Designer, then provision its API key on the server. Give it the position and permissions appropriate to the work, not unrestricted administrator rights.

A simple integration loop:

1. Discover the application's organization and actor via bootstrap.
2. Read My Tasks for that actor, or receive signed event notifications and then read current task state.
3. Start a permitted Backlog task, or use Pull for eligible Pool work.
4. Read the instruction and authorized input values. Execute the actual operation in the external system, using its own durable correlation or idempotency ID.
5. Save or upload the real result. Submit direct assignments with submit; complete ordinary process stages with complete.
6. Record the returned task revision and outcome. Handle conflicts, reassignment and cancellation without sending a stale result.

Use bounded polling and backoff; a webhook can wake the program but does not replace its authorized task reads. Do not assume that appointing an Algorithm automatically deploys or runs your program.

Native Cortex digital-worker provisioning, session transport and result mapping are not documented as available integration features in this edition. The API described here is the standalone Operanda contract for existing accounts and software executors.

## Before going live

Verify the complete flow on a test organization: authentication, permitted assignment or process launch, execution, result and file delivery, manager acceptance where required, replay handling and denied access from an unrelated account. Test actual HTTPS webhook delivery if you use it. Keep credentials outside source code and record the Operanda version against which your integration was tested.
