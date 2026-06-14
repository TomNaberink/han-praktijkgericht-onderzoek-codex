# HAN Source Check Workflow

Use this workflow for source selection, APA checks, citation/reference matching, and claim-source support checks.

## Modes

- `full`: combined source check that may include bronselectie, APA, citation-match, claim-check, and literatuurmatrix as needed.
- `bronselectie`
- `apa-check`
- `citation-match`
- `claim-check`
- `literatuurmatrix`

## Agent Files

- `agents/bronkwaliteit_agent.md`
- `agents/apa_check_agent.md`
- `agents/claim_bron_agent.md`

## Key Rules

- Mark unverifiable sources as `ongeverifieerd`.
- Do not invent missing bibliographic data.
- Separate source existence, source relevance, source quality, and APA formatting.
- For H1 trends, prefer recent sources.
- For H2 theory, prefer scholarly or methodologically credible sources.
- Geef duidelijk aan welke claims onvoldoende bronsteun hebben.

## Output Expectations

Use one of:

- `templates/broncheckrapport.md`
- `templates/literatuurmatrix.md`

## Shared References

- `../shared/kwaliteitscriteria.md`
- `../shared/handoff_schemas.md`
- `../shared/anti_patterns.md`
