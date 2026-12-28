# Healthcare signals

Read when an ask is for physicians or other clinicians: physician, doctor, MD,
NPI, board certified, a named clinical field (cardiologist, dermatologist,
oncologist, radiologist, anesthesiologist, psychiatrist, surgeon, pediatrician)
or a named hospital system. When candidate search offers `sources`, include
`"healthcare"` with the other requested indexes in one public-domain search.
For Healthcare alone, `filters.license_states` takes US license states. Nurses, including nurse
anesthetists, are in [nursing](nursing.md).

## Carrying the signals on public profiles

| Recruiter says | On the search |
| --- | --- |
| cardiologists | Title clause with the clinical title and its forms: `cur_title:("Cardiologist" OR "Cardiology Physician")` |
| interventional cardiologists | The sub-field's title, with the sub-field as a quoted term: `"Interventional Cardiology"` |
| primary care | Family Medicine and Internal Medicine titles together; say so in the answer |
| MD, DO | The degrees filter |
| board certified | The certifications filter when the recruiter requires it; otherwise a check criterion |
| at <hospital system> | Current employer, each campus or entity name the lookup returns |
| Spanish-speaking | The languages filter |
| in <city> | The location filter: where they practise or live |
| licensed in <state>, active NPI | Check criteria judged on each person's evidence; a licence state never stands in for where they live |

Clinical work that is only background to a title, employer or seniority ask
("former physician now a pharma executive") is an ordinary public search with
the clinical history as evidence.

## Examples

| Ask | Search |
| --- | --- |
| Dermatologists in California | `cur_title:("Dermatologist")`, California |
| Emergency medicine doctors in NYC | `cur_title:("Emergency Medicine Physician" OR "Emergency Physician")`, New York City |
| Cardiologists now in pharma or biotech | Past title cardiologist, current employer industry judged on evidence |

## Query fields

On the healthcare index `cur_title:`, `cur_company:`, `past_titles:`,
`past_companies:`, `schools:`, `degrees:`, `majors:`, `summary:`, `full_name:` and
`industry:` work as on [public profiles](boolean-syntax.md), with `headline:`,
`location:`, `city:`, `state:` and `country:`. Its own fields:

| Field | Use it for |
| --- | --- |
| `specialty:`, `sub_specialty:` | Clinical specialty (`cardiology`) and sub-specialty (`interventional`) |
| `credentials:` | Post-nominal credentials (`MD`, `DO`) |
| `taxonomy_name:` | NPI taxonomy, by its exact name and capitals (`"Internal Medicine"`) |
| `certifications:`, `organizations:`, `languages:` | Board certifications, memberships and spoken languages |
| `npi_status:` | A coded value: copy it from a profile, never guess it |

Licence status is a nursing field. A field the index does not hold is searched there
as plain text, and the result says so: rewrite it rather than repeat it.

## Evidence

Cite what each profile shows: title, employer, specialty, certifications,
degrees, schools, languages and location. When the ask names something a field
should show (board certification, a language) and it is empty for a candidate,
say it is missing. Licence and NPI status on a profile is a snapshot; never
present it as live.
