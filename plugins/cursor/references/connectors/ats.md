# Choose the ATS connection for the task

SeekOut's integrated ATS and an ATS plugin connected to the conversation are
separate paths. Access to one does not establish access to the other.

For SeekOut ATS search or export, check the account's ATS capability with
connection details included. Use its returned connection ID, provider and name;
read the availability reason before choosing a destination. A failed or refused
capability read is not proof that no integration exists. Each operation checks
access again; a listed connection does not promise every ATS action.
An empty feature list leaves a capability unknown, not unsupported.

Installing a plugin does not automatically connect the existing SeekOut
account. Setup reads connection metadata only, as the
[connections index](README.md) (section “Finding a missing connector”) says.

For a selected recruiting task, inspect actual job-list/read actions before use.
Verify the provider/account scope separately. Reuse an explicit or unique
account match; otherwise resolve it within the current question budget.
Never choose among ambiguous accounts just because one reader is available.

Read a bounded set of open jobs from the selected account using supported
filters, then the chosen job's full context as needed. Connection metadata,
pipeline counts and candidate-search/filter vocabulary are not open-role or
job-description records. Exclude non-job actions and sentinel entries such as
exporting prospects from role choices. Preserve returned job IDs, locations, source dates
and read limitations. When a task uses a JD fallback, read actual source content and
preserve its provenance; a pasted brief or public job page is not an ATS import.
A bare ATS job ID needs a working authorized reader. If the last answer cannot
be read and no usable context remains, explain the gap and stop: no question
beyond that workflow's budget, no retry loop, no example role and no invented brief.

For live applications, interview feedback or stage changes through a connected
ATS plugin, use that plugin's available actions and returned job/application IDs.
SeekOut capability checks do not discover host plugins or grant them access.
Do not pass a SeekOut connection ID as a provider record ID, or switch paths to
retry an uncertain write. An ATS stage is not a workspace status: a change in
one is never written to the other unless the recruiter asks for both.

Keep the source, account, job and observation date explicit. Synced SeekOut
results and live ATS records can differ; never merge their counts. Read the
chosen provider adapter, such as [Ashby](ashby.md) or [Gem](gem.md), for its
record model. Keep the selected identities in the [workspace handoff](workspace-context.md).
Setup performs no job-to-workspace linking. A selected task may reuse a confirmed
mapping; claim a persisted association only after a supported write confirms it.

## A workspace's job, and an ATS only a plugin reaches

A workspace is for one job. Link it only to a job the recruiter picked or plainly named,
and say the link only after SeekOut confirms it. A job read through the recruiter's own
ATS plugin is linked as a plugin job: SeekOut cannot read that ATS itself.

A job read through SeekOut's connection, whatever ATS it is, carries its requisition
when the ATS names one: name the job by its title and requisition, and link it with
that requisition. A linked job can since have closed: its read says so. Say it is
closed before working on the role as open.

When the job is reached only through the plugin, SeekOut knows its applicants only from
what chat attaches. To review them: read the job's applications through the plugin;
find each applicant's SeekOut profile from their name with their email, LinkedIn URL or
current employer; add the people found to the workspace; then attach what the ATS says
about each (their ATS id and page, and their applications, newest first, with the
read's date). SeekOut adds people only from a search that found them, so a match alone
cannot be added. Search for the people matched in all regions (`index: "all"`), up to 25
at once with `url:(first-handle OR second-handle)` from their LinkedIn addresses, else
`full_name:("First Last")` with their employer. Add the rows that are the same people
from that search: the row with the same candidate key or, if no row has it, the only row
with the same name, title and employer. An applicant without one sure match, or whom the
search did not find, is listed by name with their ATS link, never added as a guess. A
refresh replaces a person's attached record. Moving a stage, adding a note or rejecting
someone is a plugin write the recruiter confirms first; it never sets a workspace status
unless they ask for both.

## A person already in your ATS

A search row or a workspace member may carry `ats_presence`. With `in_ats: true`, the
person already has a record in the recruiter's ATS: say so by its provider ("already in
your Greenhouse") before suggesting outreach or an export, so the recruiter can check the
record first. `in_ats: false` means SeekOut checked and found none. No `ats_presence` is
unknown: never say a person is not in the ATS from its absence. The marker names presence
only; it carries no application, stage or status, so read the ATS before claiming any.
