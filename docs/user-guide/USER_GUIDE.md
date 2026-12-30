# Operanda User Guide

**Version 0.1.26 · English**

Operanda helps you organize a team, assign work, and see what has been done. You can start with direct assignments today and design repeatable business processes later. No process design is needed to issue a direct assignment.

The examples use Northstar Studio, a fictional company. The screenshots show the actual application; names and example data are illustrative.

## Contents

- [Quick start — your first assignment](#quick-start--your-first-assignment)
- [Organize your company](#organize-your-company)
- [Add and connect people](#add-and-connect-people)
- [Manage daily work](#manage-daily-work)
- [Design a repeatable process](#design-a-repeatable-process)
- [Run a business process](#run-a-business-process)
- [Find completed work and monitor performance](#find-completed-work-and-monitor-performance)
- [Personal settings](#personal-settings)
- [If something is not working](#if-something-is-not-working)

## Quick start — your first assignment

### 1. Create your organization

Open your company's Operanda address and sign in. If self-registration is enabled, use **Create account** and confirm your email. If registration is closed, ask your administrator for an account or invitation. Google sign-in is available only if configured by your administrator.

After signing in for the first time, choose **Create an organization**, enter its name and time zone, and click **Create organization**. If you are joining an existing company, open the invitation link you received instead.

![Create or join an organization](screenshots/01-getting-started/03-onboarding-choice.png)

### 2. Create two positions

Open **Organization Designer**. Create a simple structure:

```text
Northstar Studio
└── Managing Director (you)
    └── Operations Specialist (your colleague)
```

1. Select the organization in the tree. Click **Position**, enter Managing Director, keep the default WIP limit and Direct allocation, and click **Create**.
2. Select Managing Director in the tree. Click **Position** again, name it Operations Specialist, and choose Managing Director as its **Administrative manager**. Click **Create**.
3. Select Managing Director and click **Assign executor…**. Choose **Person → Existing person**. Search for yourself; if necessary, enter your exact username and click **Find account**. Select your account and confirm.
4. Select Operations Specialist and click **Assign executor… → Person → New person**. Enter your colleague's name and personal email, then confirm.

Creating an organization gives you administrative and design permissions, not an executive position. Assign yourself to the manager position explicitly. The administrative manager defines who can issue direct assignments; a structural parent alone is not enough.

### 3. Invite your colleague

Open **Users**, select your colleague, and click **Send invitation**. Confirm the invitation. Your colleague opens the link and creates or signs into an account. Wait until the connection status is **Connected**.

Creating a person or assigning a position does not send an email automatically. A position may be occupied even if its holder has not connected yet.

### 4. Give the first assignment

Open **Workspace**, choose Managing Director in the top **Executor** selector if necessary, and click **New task → Direct assignment**.

Enter:

- **Name:** Prepare a customer proposal.
- **Assignment content:** Prepare a proposal based on the customer's requirements and attach the finished PDF.
- **Completion criteria:** Price agreed; delivery plan included; PDF attached.
- **Assignee:** your colleague.

The name, content and assignee are required; criteria and all other fields are optional. Click **Assign**.

![Creating a direct assignment](screenshots/06-direct-assignments/01-create-direct-assignment.png)

Your colleague opens **My Tasks**, selects the assignment from **Backlog**, clicks **Start work**, completes the checklist, writes a result and clicks **Submit for review**. You open **My Orders**, find the assignment under **Under review**, and click **Accept** when satisfied.

That is enough to begin working. You can build a more detailed structure and processes later.

## Organize your company

Use **Organization Designer** to define who is responsible for what, not to reproduce every detail of your company's formal structure.

### Units and positions

A **unit** groups positions or other units, such as Finance or Operations. A **position** represents a role with responsibilities, an administrative manager and one or more appointed people.

Select the intended parent in the tree, click **Unit** or **Position**, enter the name and click **Create**. Use the **Structural parent** field to correct where a new item belongs. For a position, choose its **Administrative manager** from eligible positions above it in the tree. To change an existing item, select it and click **Save** after editing.

![Organization structure and position settings](screenshots/02-organization/01-organization-structure.png)

A position can be vacant. You can design the structure and processes before filling every position.

### Describe responsibilities

Select a position and click **Edit mandate**. Start with the purpose, expected results, main activities and authority. Add duties, constraints and requirements where useful. Save the mandate. Use **Job description** to review a printable description of the position.

![Editing a position's mandate](screenshots/02-organization/02-mandate-purpose.png)

The mandate describes ongoing responsibility; an assignment describes a particular piece of work. You do not need to fill every mandate field before issuing tasks.

### Set working rules

- **WIP limit:** the maximum number of tasks a person can have in progress in this position. It does not limit the backlog.
- **Allocation:** Direct assigns work to a particular person; Pool lets eligible holders of the position pull work; Automatic selects an available holder based on current workload.
- **Assignment authority:** a manager can issue direct assignments to administrative subordinates. Grant additional authority only where needed, for the whole organization, own unit, selected units or selected positions.

The allocation setting is used for process work. Direct assignments to a named colleague remain personal.

## Add and connect people

Open **Users** in the selected organization. You need the organization's Administration permission.

![Users and their positions](screenshots/03-people/01-people-directory.png)

1. Click **Add person**, enter the person's name and, if known, personal email; click **Save**.
2. Select the person, choose **Assign to position…**, select the appropriate vacancy or occupied position, and confirm. A person may occupy more than one position.
3. If the person needs to administer the organization or design it or its processes, grant the relevant **Scoped permissions** and save. Ordinary employees do not need these permissions to do their assigned work.
4. Click **Send invitation** when ready. You can also select several prepared people and send their invitations together.

A personal email is preferable. If it is absent, a configured position mailbox can be used to deliver an invitation. If several people share a mailbox, each must choose their own name in the invitation and use their own account. A shared position mailbox is not a personal login or password-reset address.

To import a team, use **Import executors → Download XLSX template**, enter names, personal emails (optional) and positions, upload the file, click **Validate file** and then **Confirm import**. Create the positions first. Import creates appointments but sends no invitations; send these separately.

If someone already has an account, you can appoint that existing person instead of creating a duplicate. Check connection status before assigning live work.

## Manage daily work

### Understand your board

Open **Workspace** and select the organization and your position (the **Executor** selector at the top). The three views show different aspects of the same work:

| View | Use it for |
| --- | --- |
| My Tasks | Work assigned to you, including your review decisions |
| My Orders | Work you initiated or assigned |
| My Organization | Work visible to you through your organizational responsibilities |

The board has five columns: **Pool** (shared work awaiting a claim), **Backlog** (assigned work not yet started), **In progress**, **Under review** and **Done**. Cancelled tasks are also marked in Done. Work closed more than seven days ago is available in the Archive.

![Assignments in the manager's backlog view](screenshots/06-direct-assignments/02-issued-in-queue.png)

### Issue and control direct assignments

Choose **New task → Direct assignment**. Write enough content for the assignee to understand the expected outcome. Add completion criteria only when useful. Set a deadline, priority, materials or parent task as needed; the deadline uses the time zone in your profile. Files are limited to 10 MiB each.

Click **Assign**. Follow the assignment in **My Orders**. A progress indicator such as 2 of 3 counts checked completion criteria, not the percentage of effort.

Open the card to see the assignee, content, current result and history. Use **Edit** to clarify requirements or change the deadline. Changes are recorded and the assignee is notified. Changing a criterion clears that criterion's check mark. Use the reassignment action to change the responsible person, or **Cancel assignment** if the work is no longer needed.

You cannot change the assignment content while the result is under review: return it for rework first.

### Do the work

1. In **My Tasks**, open the assignment in Backlog and click **Start work**.
2. Read the content, review the assignment materials and check off criteria as they are completed.
3. In **Result**, write what you actually did, where the output is, and anything still outstanding. Attach the result files. Click **Save** to preserve intermediate work.
4. Click **Submit for review**. A non-empty result is required. If criteria remain unchecked, you can confirm submission anyway; your manager decides whether the result is sufficient.

![An assignment in progress with criteria and draft result](screenshots/06-direct-assignments/04-work-in-progress.png)

Use the task's **Chat** for questions and discussion. If your manager changes the assignment while you are editing, review the new requirements and use **Refresh and continue** when prompted. Your typed result is retained; do not assume modified criteria are still fulfilled.

If the work cannot be done, use **More actions → Report that it cannot be done** and explain why. The authorized manager can resolve the situation, for example by appointing another assignee.

### Accept or return work

In **My Orders**, open the submitted assignment marked **Your decision**. Check the content, criteria, actual result and files.

![Reviewing a submitted assignment](screenshots/06-direct-assignments/06-return-for-rework.png)

- **Accept:** the result is sufficient; close the assignment.
- **Return for rework:** explain what must be corrected in **Remarks**. The assignment returns to the assignee's backlog.
- **Cancel assignment:** stop work that is no longer required; confirm the cancellation.

The result and criteria are read-only during review. You may accept a result even if not all criteria have been checked. Each submission and decision remains in **History**. The assignee can review the completed assignment but cannot edit it.

## Design a repeatable process

Use a business process when the same kind of work repeatedly passes between positions. Keep the first process simple; direct assignments remain available for ad hoc work.

Example: a customer enquiry is prepared by Operations, reviewed by the Managing Director, and then completed.

### Create the process

Open **Process Designer**. You need Process Design permission.

1. Click **New process**, enter a name (e.g. Customer enquiry), and click **Create**. The first draft is created automatically.
2. Add an **Initial** state, two **Working** states and a **Final** state using the state palette. You can click the palette buttons rather than drag them.
3. Select each working state. Give it a meaningful name and an **Instruction** explaining the work. Set **Assignment** to Position and choose the appropriate position. For a stage that should return to the person who started the task, choose Initiator instead. Leave allocation at the position default unless there is a reason to change it. Save each state.
4. Connect the states in the order of work. Drag from the right connector of the source state to the left connector of the target state, or use **Transition** and select Source and Target. Give each transition a meaningful name. For a simple process use normal transitions and manual routing.
5. Open **Triggers → New trigger**. Give the trigger a name, select the Initial state, choose Manual, leave Active checked, and select the **Generator positions** allowed to launch it. Click **Create**.
6. Click **Check**, fix any reported problems, then click **Publish**.

![A process diagram in Process Designer](screenshots/04-process-designer/01-process-canvas.png)

Use **Arrange** to place initial states on the left and final states on the right; **Undo layout** restores the previous positions. Select a state to focus on its transitions. Turn **Show labels** off to keep only labels for the selected transition and transitions of the focused state. Select a transition to adjust its curve or label and reset its geometry if needed. These visual changes are saved with the draft and copied when the version is cloned. Check reports structural problems by state name, including unreachable states and working states without a route to a final state; cycles with an exit are allowed.

A process stage is assigned to a position, not permanently to a particular employee. Positions from different units can be used in one process.

### Add information that travels with the work

Use **Attributes → New attribute** to define fields such as customer name or scope. In each working state, use **State form** to choose which attributes are hidden, read-only or editable and which must be supplied. Save the form. Preview it before publication. Only introduce the fields that people need to do the work.

To change a published process, use **Clone to draft**, make changes, check and publish the new version. Work already started continues using its original process version.

## Run a business process

1. Open **Workspace → New task → By business process**.
2. Choose the appropriate **Trigger**, enter the task name and fill in the required launch fields.
3. Select a task responsible if required. For a directly allocated position stage, a single eligible stage executor is selected automatically; if there are several, choose one. If none are available, confirm waiting for assignment explicitly.
4. Click **Create**.

![Launching a business process and selecting the initial stage executor](screenshots/07-business-processes/05-launch-with-stage-executor.png)

The current stage executor opens the task in Workspace, clicks **Start**, follows its instruction, supplies the required information and clicks **Complete**. If there are several allowed transitions, choose the one matching the outcome. When needed, select the executor of the next stage from the eligible holders of its position.

![Handing a task over to the next department](screenshots/07-business-processes/07-handoff-to-operations.png)

A task waiting for assignment is not a shared pool task. An authorized manager must assign it when an eligible person becomes available.

For genuinely shared Pool work, use **Pull next task**. You can pull only when your personal backlog is empty and you have free WIP capacity. Do not select arbitrary items from the Pool. For Automatic allocation, Operanda selects an eligible person. In every case, the WIP limit controls work in progress.

### Return work to the Pool for a later time

When the next stage goes to a Pool, the completion form shows an optional **Do not start before** date and time, in your profile time zone. Use it when the work cannot continue before a known moment, for example when a client asked to be called back on Tuesday at 10:00.

Example of a repeated contact: the process designer adds a transition from the **Contact** stage back to itself (for example, **Call back later**) and gives that stage Pool allocation for the assistants' position. After the call the assistant chooses **Call back later**, sets **Do not start before** and clicks **Complete**. The same task returns to the Pool of the position. It stays visible there with the mark **From …**, but **Pull next task** skips it until that time and gives other ready work instead. From that moment any assistant pulls it as usual. It is not reserved for the person who set the date.

**Do not start before** is not a deadline. A deadline or stage deadline is a commitment and is reported as overdue when missed; **Do not start before** only says when the work may be taken. Setting it does not move any deadline, and a stage timer or event still works as designed, so do not give such a stage a timer that contradicts the date. The field appears only when the next stage goes to a Pool; it is not available for direct assignments or for stages assigned to a particular person, and the server rejects it there.

## Find completed work and monitor performance

Use **Workspace → Archive** to find completed or cancelled work, including tasks no longer shown on the board. Select the appropriate workspace view first, then filter by closing dates, name, responsible person or stage executor, initiator, process and status. Click **Apply** and open a matching record. Access depends on your role and permissions.

![Archive filters and results](screenshots/09-archive/01-task-archive.png)

Use **Analytics** in Workspace to review workload, overdue tasks, completions, durations and exceptions grouped by the available dimensions. Investigate the work behind the numbers: the count of tasks or checked criteria is not a measure of employee productivity by itself.

## Personal settings

Open **Profile** using the icon in the upper right. Set your display name, language and time zone, and save. Deadlines are displayed according to your personal time zone. Check that it is correct before setting deadlines.

### Receive notifications by email or on your devices

Notifications inside Operanda are always on. In **Profile → Notifications** you can also turn on:

- **By email** — sent to the address shown there: your own address or, if Operanda has none, your work address in that organization — the mailbox of your position or the address at which you accepted your invitation. A work mailbox receives messages of its organization only, and everybody with access to it sees them. If there is no address, the switch is unavailable. After 30 messages in an hour the rest are sent later.
- **On this device** — sent to this browser even when Operanda is closed. Your browser asks for permission, then a test notification arrives; the device is on once Operanda confirms it. Repeat this on every device you want to use. **Turn off on all devices** stops them all.

These messages contain only the kind of event and a link. The link asks you to sign in if needed and opens the task only if you still have access. If you are in the middle of typing, Operanda asks before leaving the page.

Signing out or changing your password turns notifications off for the device; turn them on again after signing in. Messages already accepted by a mail or push service may still arrive.

**Install Operanda as an app.** In Chrome or Edge use **Install Operanda** in the same section or the browser menu. On iPhone and iPad (iOS 16.4 or later) open Operanda in Safari, choose **Share → Add to Home Screen**, and open it from there: device notifications work only in the installed app. Not every browser supports installation or notifications, and a phone may delay them to save power. Operanda needs a connection; it does not work offline.

Step by step for Android and iPhone: [Install Operanda on your phone](INSTALL_ON_PHONE.md).

### Work from a phone

Open the same address, or the installed app. On a small screen Operanda shows the workspace made for daily work:

- Swipe left or right to move between the board columns, or tap a column name; the number shows how many tasks it holds. A swipe never moves a task: use the buttons inside the task.
- Choose **My Tasks**, **My Orders** or **My Organization** in the list above the columns.
- Tap the organization name to change the organization or position. **Sign out** is in **Profile**.
- **Back** closes the open task or form and returns you to the same column.

If something is not saved, Operanda asks before closing a window, on a computer as well. Organization and process design, user management and analytics are available on a larger screen.

### Update the page after a new release

When your organization's Operanda has been updated while you have it open, a line **A new version of Operanda is available** appears at the top. Click **Update** when it suits you: Operanda never reloads by itself. If something is not saved, Operanda asks first; choose **Stay** to save it. You stay signed in, and notifications on this device keep working. This is the same in the browser and in the installed app.


## If something is not working

| Problem | What to check |
| --- | --- |
| I cannot issue an assignment. | Choose your own appointed position in the Executor selector. Check the administrative manager or additional assignment authority, and that the colleague is connected. |
| A colleague is not receiving tasks. | Check the appointment and connection status in Users; send or repeat the invitation if needed. |
| I cannot start work or pull a task. | Check your WIP limit; for Pool work, finish or start the items already in your personal backlog first. Pool tasks marked **From …** can be pulled only from that time. |
| A process is missing from New task. | Check that it is published, the trigger is active and your position is among its Generator positions. |
| A task is waiting for assignment. | An eligible person must occupy the target position; an authorized manager can assign the waiting stage. |
| I cannot save after another person edited the assignment. | Refresh, review the current data and continue or discard the old draft as appropriate. |
| I cannot see a completed assignment. | Open Archive in the relevant workspace view and check the filters and your access rights. |

Start small: create the positions, connect the people, issue real work, and formalize repeated workflows when the need becomes clear.
