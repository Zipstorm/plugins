# Nursing

When candidate search offers `sources`, include `"nursing"` with the other
requested indexes in one public-domain search. For Nursing alone, use
`filters.license_states` for a US license state and `filters.nurse_types` for
a nurse type the search lists.
For public profiles, use the requested nursing role, unit, employers and geography.
Keep nurse types distinct: RN, LPN/LVN, NP and CRNA are not interchangeable.
Pair full titles with abbreviations; put specialty/unit terms beside the title,
for example `cur_title:("Registered Nurse" OR "RN") AND ("NICU" OR "Neonatal Intensive Care")`.
CRNAs are nurses; anesthesiologists use the [physician recipe](healthcare.md).

On the nursing index the query takes the [healthcare fields](healthcare.md) and these,
each matching the value as profiles write it; prefer the licence-state and nurse-type
filters when the search lists them:

| Field | Use it for |
| --- | --- |
| `license_title:` | Licence title (`"Registered Nurse"`) |
| `license_status:` | Licence status, capitalised (`"Active"`) |
| `nurse_type:` | Nurse type by full name (`"Registered Nurse"`), not an abbreviation |
| `nurse_license_state:` | Licence state by full name (`Texas`, not `TX`) |
| `nurse_license_number:` | One known licence number |

Use supported degree/certification filters only when required. A named hospital
is an employer; a hospital category needs a verified list or supported filter.
A licence state, compact status or willingness to travel does not establish
residence. Keep these as explicit verification conditions when the source
cannot enforce them; never invent a public-search licence filter.

Cite the profile's actual title, unit, employer and credentials. Preserve
self-reported post-nominals without claiming current licence verification.
Missing or truncated evidence is unknown, not a failed licence. Never invent
licence numbers or infer eligibility from the title. Refer current licence
status to the appropriate authoritative source.
