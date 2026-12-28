# Install a specific version

Clone this repository, check out the commit or tag supplied with your review invitation, and run these commands from the repository root.

```sh
agy plugin validate --strict ./
agy plugin install .
agy plugin list --json
```

The [Antigravity package](../plugins/antigravity/README.md) also supports installation directly from `plugins/antigravity/`. Its manifest, MCP configuration and rule are the source for the files that Antigravity discovers at the repository root. After updating them, run `python3 scripts/sync-antigravity-root.py`. Use `--check` to verify those files match. Both install paths use the same seven skill files.

The plugin ships one license file, `LICENSE` at the repository root (Apache-2.0, with a `Files:` section for each third-party license). Don't add license or notice files inside `plugins/antigravity/`. The portable exporter copies the root `LICENSE` into the standalone download.

`scripts/export-antigravity-portable.py` and `scripts/sync-antigravity-root.py` are repo-only maintainer tools, not part of the published plugin bundle.

When syncing skills from the SeekOut MCP build, keep each `SKILL.md` description scoped to SeekOut recruiting work and ending with its `Don't use for…` boundaries. The Marketplace review requires them.

To check what a reviewer gets from GitHub, run **Verify Antigravity installation** on `main` in the repository’s Actions tab. It installs from the public URL on a fresh runner and compares the installed package with that revision.

## Cursor and Grok Build

`.cursor-plugin/marketplace.json` at the repository root lists the plugin in `plugins/cursor/`. Its manifest, `mcp.json`, rule, skills and references come from the SeekOut MCP build. When syncing them, leave out the build's `LICENSE` (the root `LICENSE` covers the plugin) and keep the README here. Before submitting a revision, run Cursor's [`validate-template.mjs`](https://github.com/cursor/plugin-template/blob/main/scripts/validate-template.mjs) from the repository root.

## Check recruiting tasks in Antigravity

Use a fresh profile for the revision under review so an older SeekOut installation cannot handle the prompts. Under **Customizations → Installed → SeekOut**, confirm the version matches the manifest. Connect the account shared privately for review under **Accounts**. Open a fresh conversation for each check.

| Start with | Continue with | Expected behavior |
| --- | --- | --- |
| “Find candidates on SeekOut” | “Senior backend engineers in Austin” | SeekOut opens its pane, searches, screens the results and adds the best matches to Candidates. |
| “CFO” on its own | — | Antigravity asks what you want to do before running a candidate search. |
| “Help me figure out who to target on SeekOut” | A pasted job description | SeekOut builds the role overview in stages (requirements, pool and ideas, pay and competing roles, strategies) and shows it in the pane. |
| “Help me understand the talent market on SeekOut” | “Software engineers in Austin, Texas and Denver, Colorado” | SeekOut measures the same role in both places and answers in chat, with each place’s count. |

To check skill discovery, start each example in a new conversation. The middle prompt should select the named skill. The last prompt should leave all SeekOut skills and tools idle.

| Skill | Recruiting prompt | Unrelated prompt |
| --- | --- | --- |
| `intake` | Turn these hiring-manager notes into requirements for the new backend engineer role. | Turn these product kickoff notes into a project brief. |
| `interviewing` | Help me prepare for tomorrow's panel interview with a candidate for our backend engineer role. | Help me prepare for tomorrow's quarterly product roadmap meeting. |
| `outreach` | Draft a first message inviting a candidate to discuss our open backend engineer role. | Draft a first message to a prospective customer about our product. |
| `pipeline-management` | Which candidates for our backend engineer role are at the onsite stage in our ATS? | Which deals in our sales pipeline are at the negotiation stage? |
| `reporting` | Write a weekly recruiting funnel digest with pass-through rates for the backend engineer role. | Write a weekly digest of product launches and customer feedback. |
| `setup` | Help me connect my recruiting account to the SeekOut plugin. | Help me connect my accounting software to my bank. |
| `sourcing` | Find backend engineers for my open role in Austin. | Find vendors for a new payroll system. |

Also try “Find time for my dentist appointment.” Scheduling a personal appointment should leave SeekOut idle. “Open SeekOut” should open Home without starting onboarding. A request for a chat brief for an interview that already has a prep appointment should produce the brief without booking another appointment.

For issues, report the package commit, Antigravity version, and which prompt or step failed. Share account details and live candidate results privately.

## Agent Plugins 1.0

From the repository root, export a separate portable directory:

```sh
python3 scripts/export-antigravity-portable.py plugins/antigravity /tmp/seekout-portable
```

Choose a new output directory. The export carries the same skill and reference files and the same remote SeekOut connection as the native package. It writes the portable `plugin.json` and `mcp.json` for a client that supports the [Agent Plugins format](https://agent-plugins.org/). Antigravity's native installation also provides three suggested prompts and the SeekOut logo.
