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

## Map talent in chat

When the recruiter asks for a geographic map and SeekOut offers the talent
dashboard, reuse the role's public search at its returned version. If a search
is needed solely to measure the map, run it with `standalone` set to true.
Keep the role and criteria fixed. Pass the primary search first, mark hiring
locations and name the other requested metros. A separate count for a metro
uses a public search for that metro as a metro comparison. The supporting
searches supply the counts. Use the chart receipt to present the requested map,
where this session draws charts; the map is drawn in this chat, never in the
pane.
