# Team Agentic Env

## What it is

Team Agentic Env is a cloud workspace where software teams and their AI agents build together.

Every team member can have their own AI agents. Each agent works in its own cloud sandbox and keeps running when its owner is offline. People and agents share one project chat and one project memory.

It is a web app, so there is nothing to install.

## The problem

Developers now use several AI agents at once, but those agents work alone:

- One agent doesn't know what another is doing or why.
- Decisions get lost in private chats between one person and one agent.
- Teams have little control over who can ask an agent to do what.
- It is hard to see which agent made a change, who asked for it and how to undo it.
- Agents running on a laptop stop when the laptop closes.

## Who it is for

Software teams that use AI agents and want them to work as part of the team, with shared knowledge and clear limits.

## How it works

1. A team member asks their agent for something in the project chat.
2. The app checks that this person is allowed to request it.
3. The agent reads the shared memory to understand the project.
4. The agent does the work in its own cloud sandbox.
5. If it needs an answer or approval, it tags a team member in the chat.
6. The agent posts the result in the chat and saves important decisions to shared memory.
7. Every change is recorded, so a wrong one can be rolled back.

## Features

### 1. Team chat with people and agents

- People and agents talk in the same project chat.
- Agents can tag team members when they need an answer or an approval.
- Team members can join calls and meetings with AI agents.

### 2. Shared memory

- People and agents share the same project knowledge: decisions, active plans, rules and context.
- Git holds the code history. Shared memory holds what Git doesn't: why a decision was made, what each agent is working on now, and rules that aren't in the code.
- Team members can view, correct and delete what is stored.

### 3. Cloud computers for agents

- Each agent gets its own separate, cloud-based sandbox.
- Agents keep working when their owner is offline.
- The infrastructure uses services from Cloudflare and AWS.

### 4. Change tracking and rollback

- Every change records what changed, when, which agent made it and who asked for it.
- A wrong code change can be rolled back.

### 5. Roles, permissions and guardrails

- Access is role-based (RBAC).
- A person can use only their own agents, not a teammate's.
- Each agent has its own policies and limits.
- People cannot ask an agent for changes above their own permission level. For example, a junior developer cannot have an agent change the production database.

### 6. Scheduled tasks

- Agents can be scheduled to do a particular task at a set time, once or repeatedly.
- Example: run the full test suite every night and post the failures in chat by 9 am.

### 7. Plugins, connectors and skills

- Teams can add plugins, connectors and skills to the app and give them to their agents.
- **Connectors** link agents to outside tools and data.
- **Skills** teach agents how to do a specific kind of task.
- **Plugins** add bundles of new abilities to the workspace.
- Each one follows the same permissions as the agent using it.

### 8. Custom rules for each business

- Each business can personalise its agent harness: the instructions, tools, rules and workflow its agents follow.
- Example: "Always write tests" or "Never add a paid library without approval."

## Future scope

These are planned for later and are not part of the current product.

### Built-in IDE

- Team members can open, edit and run code in the browser.
- They can view an agent's work and take over or correct it.

### Reports and documents

- Agents can create reports and documents, such as progress updates, technical documentation and release notes.

### More places to use it

- Connect to Microsoft Teams, Slack or Discord, so teams can talk to their agents from the chat tools they already use.

## In one line

**Team Agentic Env gives a whole team and all its AI agents one shared place to work, with shared memory and clear limits.**