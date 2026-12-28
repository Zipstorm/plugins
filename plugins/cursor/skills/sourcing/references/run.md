# Run and show a search

Use the role's workspace for a search that belongs to it. Reopen a saved search in SeekOut from its returned
reference; if results expired, rerun its saved criteria in SeekOut. Before
refining, read the search's current state in SeekOut and resend the whole query, filters and region with only the intended
change. Independent searches and what-ifs get separate searches. Follow shared
[recovery](../../../references/troubleshoot.md) (section “Recover interrupted work”) when interrupted.

Write one search strategy description for every search you run or refine, saved
or not, and send it as the search's summary: one or two plain sentences starting
"This search finds", saying who and where it finds and what that experience is
evidence of for the role. SeekOut shows it above the results, and it becomes the
strategy's description if the search is added to the strategies, so write no
second one then.

Inspect the returned query, resolved entities, applied filters and decision.
Dropped filters or a refused region mean the search did not run as requested,
not zero matches. Use complete returned retry filters for an unambiguous repair;
ask about materially ambiguous names. Do not substitute a parent company, drop
a named constraint or retry an uncertain paid operation automatically.

Check rows against required criteria and exclusions; use SeekOut to read fuller
profiles when previews cannot support a claim. Missing evidence remains unknown.
A row whose `ats_presence` has `in_ats: true` is a person already in the recruiter's
ATS: say so by its provider ("already in your Greenhouse"), as the
[ATS connector notes](../../../references/connectors/ats.md) (section “A person already in your ATS”) say. Read more pages from
SeekOut only until the requested number is reached or results are exhausted. Preserve
partial results, returned profile/search identifiers and source links.

When the recruiter asks about GitHub, set `enrich: ["github"]` with
`detail: "full"` on the search, so the profiles it delivers carry the person's
GitHub section. For a technical role, read
`search_enrichment.added_sources_cost_credits` from get_account_capabilities:
when it is `false`, set it as well; when it is `true` or absent, offer it first,
because added sections can cost credits
([GitHub and open source](../../../references/packs/github.md)).

## Prior contact

For people being handed over, use available ATS/mail evidence to check prior
contact. Join by profile/email or corroborating professional anchors, not name
alone. Report outcome, date and source without private message text. Preserve
opt-outs; say when contact history could not be checked.

Present the search in SeekOut once, with scope, material limitations and any
refinement explained briefly in chat. Do not repeat the candidate list when
the pane already shows it. Follow shared [evidence](../../../references/evidence.md)
and the relevant [connector note](../../../references/connectors/README.md)
when reading another system.
