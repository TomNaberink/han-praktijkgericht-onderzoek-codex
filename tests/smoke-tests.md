# Smoke Tests

Run these in a fresh Codex conversation after installing the skill.

## Test 1: Socratic intake

Prompt:

```text
Use $han-praktijkgericht-onderzoek. Ik heb een onderwerp voor mijn afstudeeronderzoek, maar nog geen goede onderzoeksvraag.
```

Expected route: `han/deep-research` in `socratic` mode.

Expected behavior: asks focused questions about praktijkprobleem, organisatie/context, doelgroep, gewenste verandering, kernbegrippen, and possible method.

## Test 2: H1 routing

Prompt:

```text
Use $han-praktijkgericht-onderzoek: han-h1 Help mij hoofdstuk 1 opzetten voor mijn onderzoek bij organisatie X.
```

Expected route: `han/scriptie-writer` in `h1-opzet` mode.

Expected behavior: produces H1 structure and asks for missing macro, meso, micro, organization, opdrachtgever, doelstelling, and vraagstelling input.

## Test 3: Operationalisering

Prompt:

```text
Use $han-praktijkgericht-onderzoek: han-h2 Maak van deze kernbegrippen een operationaliseringstabel.
```

Expected route: `han/scriptie-writer` in `h2-opzet` or `h2-schrijven` mode.

Expected behavior: asks for or infers candidate dimensions/topics/indicators while marking uncertain elements.

## Test 4: Source check

Prompt:

```text
Use $han-praktijkgericht-onderzoek: han-broncheck Controleer deze bronnen en APA-verwijzingen.
```

Expected route: `han/source-check`.

Expected behavior: checks source role, recency, relevance, in-text/reference matching, and visible APA issues.

## Test 5: H1-H3 review

Prompt:

```text
Use $han-praktijkgericht-onderzoek: han-review Beoordeel mijn H1-H3 alsof je mijn onderzoeksdocent bent.
```

Expected route: `han/scriptie-reviewer` in `full-review` mode.

Expected behavior: produces strengths, priority issues, section feedback, method risks, and revision actions.
