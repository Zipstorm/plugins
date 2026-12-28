# GitHub and open source

When candidate search offers `sources`, include `"github"` with the other
requested indexes in one public-domain search. For public profiles, use
the requested role and language/project terms.
Use clear alternatives for ambiguous technologies, such as Go/Golang. A named
GitHub organization supplies project context, not an employer or title. Search
the project's everyday name rather than its organization slug. Maintainer is
a contribution to verify, not a job title.
Do not invent public-search repository, star-count or maintainer filters.

On the GitHub index `cur_title:`, `cur_company:`, `past_titles:`, `past_companies:`,
`schools:`, `degrees:`, `majors:`, `summary:`, `full_name:` and `industry:` work as on
[public profiles](boolean-syntax.md). Its own fields:

| Field | Use it for |
| --- | --- |
| `topics:` | Topics on the person's repositories (`kubernetes`): technology evidence |
| `contrib_repos:` | Repositories the person contributed to, by project name: open-source contribution |
| `organizations:` | GitHub organizations the person belongs to: project membership, never an employer |
| `headlines:` | GitHub profile headlines |
| `locations:`, `cities:`, `states:`, `countries:` | Location text on the GitHub profile |

It has no programming-language field: write a language as plain text. A field the
index does not hold is searched there as plain text, and the result says so: rewrite
it rather than repeat it.

When the recruiter asks about GitHub, repositories or open-source work, set
`enrich: ["github"]` and `detail: "full"` on the public search. For a software,
data or other technical role where they have not asked, read
`search_enrichment.added_sources_cost_credits` from get_account_capabilities
first. When it is `false`, set `enrich: ["github"]` too. When it is `true`, or
absent, offer it and set it only if they agree: added sections can cost
credits, and the search's quote includes them when SeekOut can price them. Enrichment adds each person's GitHub section (languages, topics,
repositories) to their profile read and card. Without it a profile read carries
public data only, even for someone SeekOut has GitHub data on. Read the result's
`enrichment`: retry the same request when it is pending, and say which sources it
lists unavailable were not added, and why.

A technology mention alone does not prove contribution. Read the linked work
when that evidence matters and the source is available. Distinguish author,
contributor, maintainer and current affiliation; “active in rust-lang” does not
mean “maintainer at rust-lang”. Missing evidence stays unknown.

Use stars, followers or repository counts only when requested, with their source
and date; they do not measure candidate fit. Confirm professional identity
before joining accounts. Keep the requested location, level and exclusions
while adding domain signals. For a search on GitHub itself, follow
sourcing's other-sources recipe and the tool's current syntax; SeekOut boolean
operators do not transfer there.
