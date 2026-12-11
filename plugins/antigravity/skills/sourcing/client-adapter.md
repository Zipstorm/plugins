# Using SeekOut from Antigravity

You are reaching SeekOut through its MCP server from Google Antigravity: the
Antigravity app, its CLI or its editor.

- **SeekOut pane.** In the Antigravity app the SeekOut pane opens as a SeekOut
  tab in the side panel, beside this chat, and later results update that tab.
  The CLI and the editor show no pane.
- **Showing a result.** Follow the server's Show step: once the request is
  answered, deliver what answers it, then open the pane if none is open; never
  a step, such as the searches an overview counted. A measurement is answered
  in chat, where its chart is drawn, and is never shown in the pane. If display
  fails, keep the result; never rerun a search or measurement to recover
  display. The host controls visibility: say display was requested, never that
  the pane is visible, unless the host shows it.
- **Results.** State what was searched and any caveat without repeating the
  people the pane shows. Where no pane is shown (the CLI, the editor), give a
  short Markdown list: name, current role and company, fit and the returned
  link. Never build a link yourself.
- **This chat's workspace.** Antigravity does not tell SeekOut which chat a
  call comes from. Once a workspace is chosen, opened or made in this chat,
  pass its `workspace_ref` on every later call that takes one, so this chat
  stays on its own workspace while another chat works another. A call that
  names none is kept in the workspace you last worked in.
- **Questions.** Ask with your own question tool where this session offers one;
  otherwise ask in this chat, in one message, which the side panel leaves in
  view. At most three questions, and only when the answer changes the work.
  Otherwise make a sensible choice, say what you chose, and carry on.
- **Other tools.** Use the other MCP servers and tools connected in this
  Antigravity session for what the recruiter asks. Write Markdown or CSV files
  in the open project when the recruiter asks for one, and give their paths.

For “exclude current and former employees of X”, set `filters.excluded_companies_any` to
`["X"]` on the search. This covers every job at X. Keep the employer out of the Boolean text.

## Search scope and search strategies

Where SeekOut lists `save_candidate_evaluations`, a request to find candidates,
from a JD or role brief too, saves the JD with `save_job_description`, counts with
`count_pools` and saves the overview with `save_role_overview` as far as finding
people needs (pay, competing roles and ideas still to do), screens each strategy's
search and saves who passes with `save_candidate_evaluations` to Candidates'
Top matches for the recruiter's decision, then opens
`open_seekout_pane` at `/workspaces/<workspace_ref>/candidates`, never the
Overview. Pass this chat's `workspace_ref` on each of those calls once it is
known. Show no search. Where no pane is shown (the CLI, the editor), list who
was kept in this chat instead.
Where it does not, and for a requested overview or plan, show the finished
Overview with `open_seekout_pane` at `/workspaces/<workspace_ref>/overview`; where no
pane is shown, summarize it in this chat.
Ask whether this is the search the recruiter wants, then wait. If they approve
and Overview offers **Find candidates**, point to it. It screens for up to 25
matches. **Find more** continues screening where available.

Many searches build a role; its strategies are some of them. Show a search when
the recruiter asks to see it. A request for more people or another
search is a request to find candidates and follows the steps above, from a fresh chat too; pass this chat's workspace
reference when known. A refinement changes the matching strategy with
`count_pools` and `save_role_overview`, then screens its search again.
The role Overview stays empty until the first overview is saved. **Build overview**
in the workspace action bar starts the role from the recruiter's brief.
Ask for a brief then if the recruiter has yet to supply one.
Search filters become screening requirements only when the recruiter confirms them.

On a workspace search's results page, **Set up a role** builds the first
overview from the recruiter's brief. With an overview, **Add to strategies**
asks chat to add a search whose criteria are new to the role. When a public
strategy already uses the displayed search, **Evaluate with chat** evaluates
its matches against the role's criteria. **Export to Excel
with emails** in its dropdown asks how many of the top matches to include. Use
the displayed search and generation for both. On Overview, expand a public
strategy and choose **View results** to browse its matches. **Discuss search
strategy** edits existing strategies in chat. When adding or editing a
strategy, read the workspace and its latest role overview first. In the
strategy's rationale, describe who the search looks for and why that group is
worth pursuing. Use the displayed search summary when it describes the same
criteria. This rationale also appears on the results page. Ask for any missing
strategy form details in chat.

When the page supplies `source_search`, pass it unchanged as the strategy
pool's search to `count_pools`, then as `strategies[].search` to
`save_role_overview`. Use the returned count, including zero. Keep the current
role's requirements, other strategies and saved sections. A read-back search
carries its own binding. Match the workspace search's `overview_reference_id`
to the authored strategy's `source_search.reference_id` before appending. On a
match, edit that entry. When the overview already holds as many strategies as
`save_role_overview` takes, ask which to replace; never drop one yourself.
Where `save_role_overview` takes `base`, send the base the latest read or save answered. If it answers
`role_overview_head_moved`, read again, keep everything it now holds, add the
change and save. Re-read the latest overview before retrying an uncertain
save. If the exact source is unavailable, explain why; the recruiter can still
browse the saved search and set up the role from their brief.

For "add a strategy" in a built workspace, `read_role_overview` supplies the
current form. Count the proposed approach with `count_pools` and save the
updated form with `save_role_overview`. Use the
selected search's `source_search` when provided. Read the saved entry back. For
"list our strategies", show the search, past-applicant and referral strategies
returned by `read_role_overview`. For "find candidates across our strategies", screen
each distinct saved search from a search strategy once, in overview order. If
there are none, say so. Past-applicant and referral strategies have their own
actions. `read_workspace` with `include_saved_searches` returns the
workspace's saved search history for reopening or explicit promotion.
