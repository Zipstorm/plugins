# Role overview

A role overview is the first page a recruiter sees for a new role: what the job
description asks, how many people meet it, what would widen that, what it pays,
which roles compete for the same people, and where to search first. Build it
straight from the job description without asking, in the
order below. Every figure comes from the job description, a count in this
conversation or a page read today; a figure with no such source is left out. A
smaller honest page is the goal.

## Starting from a workspace search

When the recruiter asks to set up a role from a search, use their role brief
or ask for the role and its stated requirements. A routine workspace search,
or one saved to a workspace, stays in search history: it becomes a strategy
only when the recruiter asks to add it. Where the tools add a shown search to
the workspace's strategies by itself, add exactly the version shown, with a
short name; its description is the one the search was run with, so write a new
one only when the tools say it has none. That needs no role overview, job
description or rubric and makes none. A workspace keeps at most 12 strategies: when they are full, show
the recruiter the numbered list and ask which one this search replaces, or
none; replace only the one they pick and add nothing with none. If the
strategies changed before the replace landed, show the new list and ask again
rather than reusing the earlier pick. Otherwise,
for an explicit request to add a strategy to a built role, read the current
overview and gather the form details. Count the proposed query and filters,
or use the selected workspace search's exact binding when supplied. Save the
strategy in that overview and verify the entry before finishing, asking
together for the missing strategy name and any specific target companies,
teams or products; its description is the selected search's own, copied. Include evidence from a
count or a source the recruiter supplied. Leave unknown optional details
empty. Search filters become screening requirements only with
the recruiter’s agreement.

## Find candidates

A request to find candidates for a role, a job description or brief included
("here's the JD, find me 10 candidates"), puts evaluated people on the role's
workspace Candidates, on Top matches, where the recruiter shortlists or passes
them, with no search page first. Once the role is known, ask one thing before
any search: tell the recruiter that finding candidates runs SeekOut searches and reads up to 100
profiles, which can use the recruiter's SeekOut credits, and wait for them
to agree. Then do it all in the same turn, asking nothing else:

1. Save the job description in the role's workspace; the save creates the
   workspace when there is none.
2. Build this overview only as far as finding people needs: the requirements
   (section 1; they become the screening rubric), the pool as written (section 2)
   and two to four strategies (section 5), each counted and saved with its search.
   Leave pay, competing roles and ideas still to do, never left out: the overview
   stays unfinished and out of sight until the recruiter asks for it. Never build
   them unasked.
3. Run the pool as written first, then each strategy's search in the overview's
   order, unless the recruiter asks for another order or for certain strategies, and
   screen each one's people from the top as [screening's Find more](screening.md)
   describes, until 25 pass or 100 are read. Save each one who passes with their evaluation, which
   adds them to Candidates' Top matches. Show no search.
4. Open the workspace's Candidates, never its Overview, and say how many you added
   and how many you read.

Where this connection cannot save a candidate's evaluation, a request to find
candidates for a job description or brief builds the whole overview instead and
shows it for review, as [reviewing the Overview](#reviewing-the-overview) says.

When the workspace already has search strategies (a second request, "find more
candidates"), skip steps 1 and 2: screen its strategies' searches again. SeekOut
skips the people already in Candidates and those passed over under the current
criteria, so only new people are added; existing candidates keep their status.

A request to change the search (a place, an employer, a requirement) or to try
another search changes the matching strategy, or adds one, with its count saved
in the overview, then screens that strategy's search as in step 3. No search is
shown on its own.

A request for an overview or a plan for the role builds the whole overview below
and shows it. When the recruiter asks to continue an overview built while finding
candidates, complete what it says is still to do and open its Overview.

## Reviewing the Overview

When the recruiter asked for an overview or a plan, once the read or save
confirms it is finished, show Overview and summarize the requirements and search
strategies. Ask “Is this the search you want, or would you change anything?” and
wait. Searching for people, reading profiles and adding people to Candidates wait
for the recruiter's choice. If they ask for edits, save and show the revised
overview and ask again. If they decline, stop. If they approve in chat and
Overview offers **Find candidates**, point to it. It screens for up to 25 matches
using the role's saved search criteria. Where Candidates offers **Find more**,
that action screens for another batch.

## When it is done

Save after each stage. When the overview read says it supports a partial save, copy the exact
`base` returned by the latest read or save, including a read with status
`none`. Send only the changes. One call can edit several sections and several
items together. Omitted sections, rows and properties are kept, including
strategies promoted before the first overview. An empty list keeps its rows.

Match existing requirements by name, ideas by title, employers by name and
strategies by the stable reference the overview read returned. To rename a requirement or idea, add the new
name or title and explicitly remove the old one in the same save. To rename
a strategy, send its reference and new title. For example, update a requirement's quote and
the role's pay range together by sending that named requirement and the
low and high ends of the role’s range inside `pay`. To remove an idea, add
`{"field":"ideas","name":"<saved title>"}` to `remove` in the same save.
To remove one or more strategies, list their references in the save’s strategy
removal field. Their
shortlisted candidates stay in the workspace. If the base changed, read again
and apply the intended edits to that version.

For an existing strategy, send its reference and the fields that changed.
A source refinement follows the same search automatically. Explicitly changing
its criteria versions the same saved search. The save reports which strategies
it kept and which it changed. On connections with an older save contract,
send the complete overview with every prior section and strategy, using the base when the read returns one.

Save these stages in order:

1. the requirements (section 1), as soon as the job description is read;
2. the pool as written and its ideas (sections 2 and 3), from one count;
3. pay and competing roles, with the pages read named in the notes (section 4);
4. the strategies (section 5).

Each save's answer says whether the overview is finished and what remains. It is
finished when every section holds measured or read content, or says why it does
not. A part that truly cannot be done is declared as left out, with its reason,
which the page shows; it is never filled with an estimate. Until the answer says
finished, keep going: never tell the recruiter the overview is done. The final
reply claims no more than was saved and names anything still missing or left out.

## 1. What the role asks

Sort what the job description asks of a candidate into five groups, as
[role criteria](criteria.md) reads a job description. A group it says nothing for
stays empty.

- **Must have**: what it states as required, and the place and working pattern.
- **Nice to have**: only what it calls preferred, a bonus or a plus.
- **Trade-off**: only where it says one thing excuses another, as one "If …, …" rule.
- **Avoid**: a background or trait it rules out.
- **Pay**: the stated range.

One item per stated requirement. A list given on one line stays one item
("JavaScript, PHP, React Native"). The listing's header (place, working pattern,
pay) is part of the job description. Duties and the company's description of
itself are not requirements; a trait it describes of the person is one only where
it sits with the requirements, and is listed once. Name each item in a few of the
job description's own words, keeping its numbers, and quote the line that
supports it exactly as written, inner quotation marks included; from a long
passage, quote its first sentence or two.

The requirements become the workspace's screening rubric: must-haves as required
criteria, then things to avoid as excluded, then nice-to-haves as preferred, each
in the order written; a rubric keeps the first ten and leaves the rest out.
When your SeekOut tools can save candidate evaluations, each evaluation judges every
criterion of the rubric; mark up to six of them as the evaluation criteria a search is
ranked on (at most three must-haves, two nice-to-haves and one thing to avoid), as
[criteria](criteria.md#the-evaluation-criteria) says: only ones a
profile can show and the search does not already settle ([evaluating
candidates](evaluating.md)). Name them when you save; a must-have no profile states
is named as not counted instead, judged when screening.

Where the client keeps the recruiter's [work log](work-log.md#default-criteria),
read its preferences before sorting, and add each default criterion to its group
beside the job description's own:

- Name it in at most 40 characters. Its supporting line is `Your default: ` and
  the recruiter's words, at most 240 characters in all; tighten longer words
  without changing their meaning.
- A default the job description already states is one requirement, with the job
  description's line.
- Employers never to source from are one thing to avoid ("Now at an off-limits
  employer"), however many entries list them. Its line names them where they
  fit, and says how many where they do not.
- Where a default and the job description disagree (it requires what a default
  rules out, names an off-limits employer as a target, or makes a default's
  must-have impossible), ask once which holds for this role, every conflict in
  one question, after the job description is saved and before this save. The
  answer is for this role only and changes no default. It settles the requirements
  for this save. Review the proposed search once the overview is finished.
- A rubric keeps the first ten: when defaults push one of the job description's
  requirements out, say which.

With no log, or one that cannot be read, build from the job description alone.
The final reply names the defaults applied, in one sentence.

Save the requirements now, before counting anything.

## 2. The pool as written

Count one pool: the role's title, with only its direct equivalents, in the role's
place, plus each must-have that people write on a profile: a named skill, tool,
language or credential, or a number of years. Things required together are each
their own keyword, joined with AND, even when one line lists them; only stated
alternatives ("Go or Rust") share a group. Use at most three keyword groups, as
**sourcing** builds a search.

A must-have that profiles do not state (taste, pace, attitude, "fluency",
"ownership") gets no keyword. Name each one as not counted; it is judged when
screening. Never invent a keyword to stand in for one. Things to avoid are
applied when screening too, not in the count, with one exception: employers the
recruiter's defaults rule out. Exclude them in the pool as written, in every
idea's count and in every strategy's search, with the excluded-employer filter
for people working there now, one employer per value (the filter for anyone who
ever worked there only when the recruiter rules out former employees too). Never
name one as a target. Say which names the count could not match to an employer.

Count the pool as written and each idea (section 3) in the same call, then save
the pool, with the search it was counted from, and the ideas together.

## 3. Ideas to widen it

An idea is one change the recruiter can take to the hiring manager: one keyword
group, the titles, the place or one filter, never several at once. Count it as
the pool as written with that one thing changed; its gain is that count minus the
pool as written. Look in this order and keep at most four ideas in all, each with
a gain above zero:

1. **A stated trade-off**, applied. Where it loosens one requirement, count the
   pool with that requirement loosened. Where it excuses everything else for a
   group of people ("if they come from X, other gaps are fine"), count that group
   twice, with only the title and place, then with every keyword of the pool as
   written; its gain is the first count minus the second.
2. **More evidence for the same requirement**: skills or tools that prove the same
   ability, added to that keyword group; or other titles for the same job.
3. **Employers as evidence**: for a must-have people rarely write down, people at
   named employers where it is the daily work, counted without that keyword. Find
   the employers on the web (section 4) and name a few of them in the reason.
4. **A wider place the working pattern allows**: the commutable metro for an
   on-site or hybrid role, the time zone or country for a remote one. Never a
   place the job description rules out.
5. **One question for the hiring manager**, at most: a must-have the job
   description does not flex, counted without it and worded as a question ("Ask
   whether PHP is needed on day one"), never as a recommendation. Choose the one
   that adds the most people and that no other idea already loosens.

Title each idea with the change that was counted, as an action in three to eight
words ("Drop 'launched new products' from the search"), never with what to check
afterwards; only the hiring-manager question is worded as a question. For a
numeric bound (years of experience, a level), count each step in the same count
as the pool as written and give the steps in the reason ("5 yrs 80 · 4 yrs 120 ·
3 yrs 210") with why this step was chosen.

Say in each idea's reason which line of the job description it rests on. The
ideas are saved with the pool; a finished overview has at least two with a gain,
or says why not.

When the counted change adds names to one of the search's filters or removes them
(a place, employers, skills, an excluded employer), save it as the idea's
`change`: the filter and the names, exactly as counted (`{"filter": "locations",
"add": ["Bellevue, Washington"]}`). A changed bound (at least 3 years of
experience where the job asks 5) is saved the same way: its filter, and the bound
counted as `"set": 3`. Accepting the idea applies that change to the role as
written and to each strategy it fits, and recounts them. A change to the query's
words has no `change`; the recruiter sends such an idea back to chat when they
accept it, to rebuild the searches with it.

## 4. What to read on the web

The first count answers the pool's largest employers. With them in hand, read the
web for what SeekOut does not hold, in this order. Open the page: a search
result's summary is not a page read. Keep the site and the date for each fact.
After two pages that do not give a fact, move on and leave it out.

1. **Companies where the hardest must-have is the product.** Search for lists of
   such companies with people in the role's place, or hiring remotely where the
   role allows it ("AI companies in Seattle", a Built In or Crunchbase list, a news
   round-up). Take five to eight names from pages you read.
2. **Open job listings for this job in this metro.** One source answers four
   things. LinkedIn's public job search needs no sign-in
   (linkedin.com/jobs/search?keywords=<job title>&location=<metro>):
   - its heading states how many roles are open for this job in the metro;
   - searched again as "<employer> <job title>" for each of the pool's largest
     employers, largest first, it lists that employer's roles: count the ones from
     that employer whose title is this job, and mark the count "or more" when the
     page is full. Leave out an employer with none: a zero is not a competitor;
   - its Company filter names the employers with the most of them: those are
     hiring heavily;
   - those titles name the teams ("Senior Product Designer, Design Systems").
     Take three to six teams or products whose work proves the hardest must-have.
   The competing employers are chosen in that order, up to six: first the pool's
   largest employers that list this job here, then the employers the Company
   filter shows with the most roles for it. An employer from neither list is not
   a competitor. In the notes, say which employers are in the pool and which are
   hiring most. An employer's own careers search works too where it shows a
   count. A city's Built In job board shows each listing's posted pay range.
3. **Layoffs** among those employers since last year. The public WARN notices are
   the steadiest source (warntracker.com/company/<employer> gives the date of the
   latest notice); a news page that names the employer works too. Mark only what
   a page says.
4. **Market pay**, when the job description states pay. Follow pay research
   (**reporting**). Read one salary page for this job title and metro at
   the level the job description implies, and compare like with like:
   - a base range in the job description: a page that gives base pay, such as
     Built In's salary page for the title and city (average, median, lowest and
     highest base);
   - total pay, or no base page readable: levels.fyi's title-and-location page
     (25th, median and 75th percentile of total pay).
   Take the page's low, median and high for a year, say whether they are base or
   total pay, and say what they are: which percentiles, how many salaries. Prefer
   the 25th and 75th percentile to the lowest and highest salary reported. Turn
   an hourly range into a year at 2,080 hours and say so. Where
   no salary page can be read, use the posted ranges of at least three open
   listings instead: the lowest, median and highest midpoint.
   Where the pay fields take a market without the role's range, read market
   pay for every role: a job description that states no pay still gets the
   market's figures, saved without a role range, which the recruiter adds
   later. Base pay is the default then. Never estimate the role's range.
   Where the pay fields take the role's total range, a total pay range the job
   description states (base, stock and bonus) is the role's total range, with
   or without a base range beside it; a base range stays the role's range. A
   total range stated alone leaves the role's range out.
5. **Pay at the pool's employers**, where the pay fields take employers and
   postings. The pool's count names its largest employers and how many of the
   pool's people each holds. For up to ten of them, read that employer's own
   page for this job and metro on a salary site that splits pay by level
   (levels.fyi's company page). Take one figure each at the level the job
   description implies, in pay's own pay type: a level page states base and total
   (Amazon L6: base $174K, total $270K), so send base as the figure when pay is
   base pay, with the total beside it where the pay fields take it. Keep what the
   page says it is: an average stays an average, never a median. Record the level as the page names it, base or total
   pay, the page and the date, and the people the count gave that employer. Use
   the opened page, not a search result's figure; the two can differ. An employer
   with no such page is left out. SeekOut weights the figures by people, so send
   no weighted figure of your own.
   For posted ranges, read listings for this job in the metro, one listing each,
   with its title and requisition id, drawn from the same two lists as the
   competing employers and in the same order, though not only the six saved
   there: first the pool's largest employers that list this job here, then the
   employers hiring most for it, up to eight. Read each
   on the employer's own careers site. A listing from any other employer is not
   saved. In the notes, say which postings are from the pool's employers and
   which from those hiring most. Mark a
   listing open only when its own page was read and still takes applications. A
   listing that is closed or gone is left out, and so is one that states total
   cash where the others state base.
   Where the pay fields take them, pay is not finished with its market figures
   alone. Once the pool is counted, its employers' figures are owed: posted
   ranges are a separate read and never stand in for them, and the save names pay
   as remaining until it holds them. Before the pool is counted, employers or
   postings will do. Where no employer page can be read, declare pay left out
   with what was tried, beside the market figures and any postings.

Reply rates and time to hire are not searched: SeekOut keeps dated benchmarks and
applies them to the pool. Only name the role's function.

Save pay and competing roles, with the pages read in the notes. Where no page gives
them, declare the part left out with what was tried.

Where pay has a field for the employers it was read for, fill it with the largest
employers the count of the pool as written named, largest first. Once pay is saved,
pay and competing roles follow the pool as written. After a later save that changes
the pool as written, compare the largest employers its count answers (a count whose
first pool is the pool as written) with the employers pay was read for. Where one it
was not read for is now among the largest, read pay for the pool's largest employers
and choose the competing employers again, as above, and save both in the same turn,
with the new list in that field where pay has it, so the overview and any pitch
drawn from it name the same employers for the same reasons.
Where only the people counts changed, save the new counts beside pay's employers and
leave the list as it is. A change to the strategies alone moves neither: competing
employers come from the pool, never from a strategy. Where pay cannot be read again
in this turn, tell the recruiter that pay and competing roles still describe the
earlier pool.

## 5. Where to search first

A strategy is a group of people worth going to before the rest, counted as its
own pool. Give two to four, each naming its targets and one line of evidence that
is a count or a page read. A target is an employer the count recognised, or a team
or product named on a page you read. Skip a strategy you cannot name targets for.

1. **Past applicants**, when an applicant system is connected: people who reached
   late rounds for similar roles.
2. **Teams whose work is the evidence**: the teams and products from the web.
   Count the role's titles and place at their employers, with the team or product
   names as keywords.
3. **Employers where a must-have is the product**: the companies from the web.
   Count the role's titles and place at those employers, without that
   requirement's keyword. Where an idea widens the place, use its place and say
   which idea it applies.
4. **Referrals**: no count. Ask for the names of the people on the team.

Find candidates on Overview screens the eligible searches supplied by the pane
in order, adding people who pass the rubric. When the pane includes the measured
pool for the role as written, it comes last: screen the strategies first, and read the role as written only once they run out. When a strategy
has its own Search control, screen its search until the requested number pass
or it runs out. When the recruiter chooses Evaluate top N, evaluate that many
people in the search's ranked order and save each evaluation as
[screening](screening.md#evaluating-candidates) describes. Attach the search to the
strategy: the query and filters exactly as you counted them, and its count as the
people figure. Attach the pool as written the same way. A figure must be the count
of the search attached to it; if you change a search after counting, count it
again before you save.

A strategy leaves out a keyword when the employer or team is the evidence for it,
so its count can be larger than the pool as written. A strategy that is only the
pool as written with one more filter is not a strategy; it is the same people.
For its evidence line, count where its people came from or went: the same titles
at one group of targets who previously worked at the other. Save the strategies; a
finished overview has at least two that carry their counted search. Name each
one's targets and evidence line wherever you can; a strategy with none to name
(past applicants) says so in its description.

A strategy's description is its search's strategy description, the one text
that search shows above its results: for a search you ran, copy its summary
exactly; otherwise write it the same way, one or two plain sentences starting
"This search finds", who and where, then what that experience is evidence of
("This search finds Seattle data engineers at Snowflake or Stripe who mention
data platform or lakehouse work. Experience on those teams is evidence of
working with Spark at scale."). Referrals say who to ask and why.

## 6. Write it

Write for an executive reader. Lead with the conclusion and the number, then the
evidence. Use short declarative sentences and plain verbs. No hedging, no filler,
no jargon, no "we believe" and no restating the job description. A title names
the action in three to eight words ("Open to remote in Pacific time"). A reason
is one or two sentences: what changes, then what was counted or read.

Every text field has a character limit, and the page is designed around it. Write
to fit the first time. If a save comes back with parts that run over, rewrite
those parts more tightly with the same meaning and figures; never cut a sentence
off or drop a figure to make room.

Copy every count exactly as it was answered and never add two counts together.
Leave out any field you have no sourced value for. Pay and competing roles have
their own parts of the overview, shown beside the ideas, and are never also
listed as ideas: give each a title and a reason, using only what the job
description offers. Mark a target as hiring or as having layoffs only from
the pages above. In the notes, name the pages read with the date, and say in a
sentence or two what was left out and why.
