# Roll out Hoppflow to your team

This page is for the admin who wants everyone on the team to have Hoppflow inside the AI they already
use. You do not need to be an engineer. Pick the sections for the tools your team uses; each one stands
alone.

What everyone gets: cited answers from your company's records, their own work, and nine ready skills
such as "start my day" and "brief me on an account". Changes inside Hoppflow, such as tasks, notes and
decisions, save under the person's own access and are audited. Anything that leaves the company, or
acts in a connected tool, waits for an approval in Hoppflow.

Two facts hold for every route below.

- **There is no password or key to hand out.** The plugin holds only Hoppflow's address. Each person
  signs in with their own Hoppflow account, picks one workspace, and chooses what to allow.
- **The server address is always the same:**

  ```
  https://api.hoppflow.com/api/integrations/governed-mcp/
  ```

| Your team uses | Do this section |
|---|---|
| Claude in the browser, the desktop app or Cowork | 1 |
| Claude Code (terminal, desktop Code tab, VS Code) | 2 |
| ChatGPT or Codex | 3 |
| You only want one person or one repository set up | 4 and 5 |

## 1. Claude for the whole organization (chat, Cowork and Claude Code)

You need a Claude Team or Enterprise plan and the Owner role. There are two steps, and admins often miss
the second.

### Step 1: add the plugin

Open **Organization settings > Plugins & skills**. If your settings list **Plugins** as its own page,
open that instead.

Choose one way to add it:

- **Upload (quickest).** Download the repository `Hoppflow/agent-plugins` from GitHub as a ZIP, unzip
  it, and make a new ZIP of the folder `plugins/hoppflow`. Then select **Add > Upload a plugin** (on the
  Plugins page: **Add plugins > Upload a file**) and choose that ZIP. To update later, open the plugin's
  menu and select **Upload new version**.
- **Sync from GitHub (updates itself).** Claude only syncs repositories that are private or internal.
  Ask an engineer to copy `Hoppflow/agent-plugins` into a private repository in your company's GitHub
  organization. Then select **Add > Sync from GitHub**, choose that repository, leave **Sync
  automatically** on, and select **Create**.

Then set who gets it. Open the menu at the end of the Hoppflow row, select **Default access**, and
choose:

- **Installed by default** to put it on for everyone, with the option to turn it off; or
- **Required** to keep it on for everyone.

### Step 2: add the Hoppflow connector

Making the plugin available does not add its connection to Hoppflow. Without this step people see the
skills, but the skills cannot reach your company.

1. Open **Organization settings > Connectors**.
2. Add a custom connector. Name it `Hoppflow` and paste the server address from the top of this page.
3. Save it.

### Step 3: tell your team

Each person connects once: in Claude, open **Customize > Connectors**, choose **Hoppflow**, and select
**Connect**. Hoppflow opens, they pick the workspace and what to allow, and approve.

To check it worked, open **Customize > Plugins** as a member and look for Hoppflow.

People who sign in to Claude Code with the same Claude account get the plugin there too (Claude Code
2.1.273 or later).

## 2. Claude Code on every machine (managed settings)

Use this when developers' Claude Code does not sign in with a claude.ai account, or when you want the
plugin enforced on every machine.

Open **Organization settings > Claude Code > Managed settings** (Owner role) and add this JSON. If you
already have settings there, merge these keys into them.

```json
{
  "extraKnownMarketplaces": {
    "hoppflow": {
      "source": { "source": "github", "repo": "Hoppflow/agent-plugins" },
      "autoUpdate": true
    }
  },
  "enabledPlugins": {
    "hoppflow@hoppflow": true
  }
}
```

At each person's next session, Claude Code installs the plugin and keeps it up to date. They cannot turn
it off. Each person then runs `/mcp`, chooses `hoppflow`, and signs in.

If your company uses device management instead, an engineer can place the same JSON in the
`managed-settings.json` file on each machine.

### If you restrict which servers and plugin sources are allowed

Add Hoppflow to your lists. These are the exact entries.

```json
{
  "allowedMcpServers": [
    { "serverUrl": "https://api.hoppflow.com/*" }
  ],
  "strictKnownMarketplaces": [
    { "source": "github", "repo": "Hoppflow/agent-plugins" }
  ]
}
```

Keep the entries you already have in each list. `strictKnownMarketplaces` is only needed if you already
use it; setting it for the first time blocks every other plugin source, Anthropic's included.

## 3. ChatGPT and Codex for the whole workspace

You need to be a workspace admin.

### Step 1: import the plugin

1. Open **Admin > Plugins** and select **Add > Import marketplace**.
2. For the repository, enter `https://github.com/Hoppflow/agent-plugins`.
3. Leave the path and the branch empty.
4. Select **Import marketplace** and authorize GitHub when asked.
5. When the import finishes, review **Import results**.

### Step 2: choose who gets it

Open the Hoppflow plugin. Under **Installation policy**, choose **Installed** for each role that should
have it, or **Available** to let people add it themselves. Then enable the app access the plugin asks
for, so members can use the Hoppflow connection.

The workspace checks the repository for updates once a day. To update now, open
**Admin > Plugins > Marketplaces**, select Hoppflow, and choose **Sync now**.

### Step 3: tell your team

Each person signs in to Hoppflow the first time they install or use the plugin.

One limit to know: ChatGPT labels an imported plugin that connects to a server as **Desktop only**. It
works in the ChatGPT desktop app and the Codex CLI, not in ChatGPT in the browser. For the browser, each
person adds Hoppflow as a custom app by its address; the steps are in Hoppflow under
**Settings > External AI clients**.

### If you restrict which servers and plugin sources are allowed

Codex reads these rules from a file named `requirements.toml`, or from the policy editor in the Admin
Console. Add this block.

```toml
# The server when a person adds it by hand.
[mcp_servers.hoppflow]
identity = { url = "https://api.hoppflow.com/api/integrations/governed-mcp/" }

# The same server when it arrives inside the Hoppflow plugin.
[plugins.hoppflow.mcp_servers.hoppflow]
identity = { url = "https://api.hoppflow.com/api/integrations/governed-mcp/" }

[marketplaces]
restrict_to_allowed_sources = true

[marketplaces.allowed_sources.hoppflow]
source = "git"
url = "https://github.com/Hoppflow/agent-plugins.git"
```

A server list in this file turns off every server that is not on it, so keep your other approved
servers in the same file. Leave out the `[marketplaces]` part unless you already restrict plugin sources.

## 4. One person, one command

**Claude Code** (2.1.292 or later):

```
claude plugin install hoppflow --marketplace Hoppflow/agent-plugins
```

Then run `/mcp` in Claude Code, choose `hoppflow`, and sign in.

**Codex:**

```
codex plugin marketplace add Hoppflow/agent-plugins
codex plugin add hoppflow@hoppflow
```

Then start a new session and sign in when asked, or run `codex mcp login hoppflow`.

## 5. One repository, set up once for everyone who works in it

Commit one small file and everyone who opens the repository gets the Hoppflow connection. Each file
holds the address only, never a secret, so it is safe to commit. This also covers Claude Code cloud
sessions, which only see what is in the repository.

**Claude Code:** save this as `.mcp.json` at the top of the repository.

```json
{
  "mcpServers": {
    "hoppflow": {
      "type": "http",
      "url": "https://api.hoppflow.com/api/integrations/governed-mcp/"
    }
  }
}
```

**Codex:** save this as `.codex/config.toml` in the repository.

```toml
[mcp_servers.hoppflow]
url = "https://api.hoppflow.com/api/integrations/governed-mcp/"
# Ask before any Hoppflow tool that is not marked read-only.
default_tools_approval_mode = "writes"
```

Each person approves the file the first time their tool sees it, then signs in once: `/mcp` in Claude
Code, or `codex mcp login hoppflow`. A repository file adds the connection but not the nine skills;
for those, install the plugin as in section 4.

Ready-made copies of every block on this page are in the `templates` folder of
[Hoppflow/agent-plugins](https://github.com/Hoppflow/agent-plugins).

## What your team can and cannot do through it

- Each person sees only what their Hoppflow role lets them see. A role change or a removed grant applies
  on the next request.
- Reading is on by default. Making changes inside Hoppflow, and proposing actions outside it, are
  separate choices each person makes when they sign in.
- Changes inside Hoppflow (tasks, notes, decisions, memory) save directly under the person's own access
  and are audited.
- Anything that leaves the company or acts in a connected tool (email, messages, invites, CRM writes)
  waits for an approval in Hoppflow. Typed text never approves, and the AI cannot approve for anyone.
- Facts about the company come with their source. If Hoppflow has no source, the AI says so instead of
  guessing.
- A workspace admin can make AI clients read-only, or limit them to chosen tools, under Settings in
  Hoppflow.
- Every call is recorded. Each person can see what their AI did, and remove its access, under
  **Settings > External AI clients** in Hoppflow.
