# Hoppflow for Claude and Codex

One plugin that gives the AI your team already uses governed access to your company in Hoppflow:
cited answers from company records, your work, and changes made under your own access. It works in Claude Code, Claude (chat and Cowork), Codex and the ChatGPT desktop app.

The plugin holds no secret. It points at Hoppflow's server, and each person signs in with their own
Hoppflow account and picks the workspace and the access they grant.

## Install

**Claude Code** (one command, version 2.1.292 or later):

```
claude plugin install hoppflow --marketplace Hoppflow/agent-plugins
```

Then start Claude Code, run `/mcp`, choose `hoppflow` and sign in. Inside a session the same install is
`/plugin install hoppflow --marketplace Hoppflow/agent-plugins` (version 2.1.275 or later).

**Codex** (CLI and the ChatGPT desktop app share this setup):

```
codex plugin marketplace add Hoppflow/agent-plugins
codex plugin add hoppflow@hoppflow
```

Then start a new session and sign in when Codex asks, or run `codex mcp login hoppflow`.
The Codex IDE extension does not load plugins; add the server there with
`codex mcp add hoppflow --url https://api.hoppflow.com/api/integrations/governed-mcp/`.

**Claude chat and Cowork, and ChatGPT workspaces:** an admin adds the plugin once for everyone.
See [Roll out to your team](docs/roll-out-to-your-team.md).

## What you get

Nine skills, one per job. In Claude Code they run as `/hoppflow:<name>`; in Codex, pick them with `$`
or `/skills`. Both hosts also load them on their own when the request matches.

| Skill | Use it to |
|---|---|
| `start-my-day` | See today's meetings, tasks due, and approvals and mentions waiting on you |
| `brief-me-on-an-account` | Get a cited brief on a customer: deals, invoices, meetings, promises, open work |
| `find-a-decision` | Find a decision, who made it, when and why, with the source |
| `prepare-for-a-meeting` | Write and save a meeting brief from the meeting's own history |
| `what-changed-this-week` | Summarize decisions, risks, finished and slipped work for the week |
| `queue-an-update` | Draft an email, message or app update and queue it for approval |
| `plan-a-project` | Turn a goal into a project with a board, a plan and owned, dated tasks |
| `pick-up-my-next-task` | Pick up a task with its brief and context, do it, and report it back |
| `report-this-session` | Record what a session decided, finished and found |

How it behaves, in every skill:

- **Company facts cite.** Customers, decisions, numbers and who said what carry the source Hoppflow
  returned. If Hoppflow has no source for a company fact, the AI says so instead of guessing. Its own
  reasoning and general knowledge need no citation, and are never presented as a company fact.
- **Changes inside Hoppflow save directly.** Tasks, notes, decisions and memory are saved under the
  person's own access and are audited.
- **Anything that leaves the company waits for an approval in Hoppflow.** That covers email, messages,
  invites and any write in a connected tool, such as a CRM. Typed text never approves.

## What is in this repository

```
.claude-plugin/marketplace.json     the catalogue Claude reads
.agents/plugins/marketplace.json    the catalogue Codex and ChatGPT read
plugins/hoppflow/
  .claude-plugin/plugin.json        Claude manifest
  plugin.json                       Agent Plugins manifest (Codex, ChatGPT)
  .codex-plugin/plugin.json         Codex manifest for older clients
  .mcp.json                         the Hoppflow server, as Claude reads it
  mcp.json                          the Hoppflow server, in the Agent Plugins format
  skills/<name>/SKILL.md            the nine skills
templates/                          files an admin or a repository can copy
docs/roll-out-to-your-team.md       admin rollout for each console
```

The skills use only `name` and `description` in their front matter and name no AI product, so the same
file loads in every host.

## Why the files are laid out this way

The two vendors' documents disagree in places. These are the choices made and where each comes from
(all read on 9 December 2026).

- **Claude manifest and catalogue.** `.claude-plugin/plugin.json` and `.claude-plugin/marketplace.json`,
  with the server in `.mcp.json` at the plugin root as `"type": "http"`.
  Source: code.claude.com/docs/en/plugins/manifest-reference, /plugins/marketplace-reference and /mcp.
  Checked with `claude plugin validate` on Claude Code 2.1.340.
- **Codex manifest: root `plugin.json` or `.codex-plugin/plugin.json`?** OpenAI's packaging guide says the
  root `plugin.json` is "the portable entry point" and that `.codex-plugin/plugin.json` files "remain
  supported as a compatibility fallback". Both are shipped. The root file follows the published schema at
  agent-plugins.org/schemas/1.0.0/plugin.schema.json, with OpenAI's display fields under
  `extensions.com.openai`. Source: developers.openai.com/plugins/build/plugins.
- **`mcp.json` or `.mcp.json`?** The same guide puts portable servers in a root `mcp.json` whose servers
  declare `"type": "streamable-http"`, and says not to rename `.mcp.json` because the formats differ.
  Claude reads `.mcp.json`. Both are shipped, with the same server name and URL.
- **Sign-in is not declared in `mcp.json` or `.mcp.json`.** The published schema
  (agent-plugins.org/schemas/1.0.0/mcp.schema.json) allows no extra key on a server entry. Hoppflow's
  server publishes standard OAuth discovery, and Claude Code and Codex both find it from the URL. See
  "Submitting to the public directories" for the one place an OAuth block is needed.
- **Codex catalogue.** `.agents/plugins/marketplace.json`; every entry carries `policy.installation`,
  `policy.authentication` and `category`. Source: developers.openai.com/plugins/build/plugins. The
  ChatGPT admin import also accepts `.claude-plugin/marketplace.json`
  (learn.chatgpt.com/docs/enterprise/plugin-management).
- **Install commands.** Claude: code.claude.com/docs/en/plugins/install. Codex: `codex plugin add --help`
  on codex-cli 0.171.0.

## No hooks, and no `bin/`

This plugin ships no hooks.

- The one hook worth having would tell each session which workspace and role it acts as. That needs a
  call to Hoppflow. Claude Code skips `mcp_tool` hooks on `SessionStart` at launch, because the session's
  servers are not connected yet, and the alternative is a script. A script on every machine is not worth
  it for a line the skills already carry.
- Claude chat ignores hooks, and OpenAI's public plugin directory does not accept a plugin that has
  them. With no hooks, one build serves every host.

There is no top-level `bin/` directory. Claude chat and Cowork refuse to install a plugin that has one.

## Submitting to the public directories

The files here install as they are. A public listing needs a little more, added at submission time:

- **OpenAI's plugin directory** asks for an OAuth block on the server entry, under
  `extensions["com.openai"].auth`, for a new public submission only. The schema rejects that key, so it
  is added only to the ZIP uploaded there, never to the files in this repository.
- **Anthropic's directory** checks the plugin folder, `plugins/hoppflow`. It needs a licence (the
  manifest's `license` field names Apache-2.0, and `LICENSE` is at the top of this repository) and a
  README of at least 40 words in that folder, added at submission time. An icon is optional.

## Licence

Apache-2.0, in `LICENSE`. It covers the files in this repository: the skills, the manifests and
the admin templates. The Hoppflow service they connect to is covered by its own terms at
https://hoppflow.com/terms.

## Privacy and security

- The plugin sends nothing by itself. The AI calls Hoppflow only through the server above, as the signed-in
  person, with the access they granted. Each call is checked against their role and recorded in
  Hoppflow's audit log.
- Access can be removed at any time in Hoppflow under Settings, External AI clients.
- Privacy policy: https://hoppflow.com/privacy. Terms: https://hoppflow.com/terms.
