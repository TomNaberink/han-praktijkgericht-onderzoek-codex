# HAN Praktijkgericht Onderzoek for Codex

A Codex skill suite for HAN students writing chapters 1 through 3 of practice-oriented qualitative research reports/theses.

## Wat kan deze suite?

- Onderwerp en praktijkprobleem aanscherpen.
- H1 opzetten en schrijven.
- H2 theoretisch kader en operationalisering maken.
- H3 methodologische verantwoording maken.
- Bronnen en APA controleren.
- H1-H3 laten reviewen alsof een onderzoeksdocent meekijkt.
- Een pipeline volgen van intake tot word-ready concept.

## Installatie

```bash
python "$HOME/.codex/skills/.system/skill-installer/scripts/install-skill-from-github.py" \
  --repo TomNaberink/han-praktijkgericht-onderzoek-codex \
  --ref main \
  --path skills/han-praktijkgericht-onderzoek \
  --method git
```

Open daarna een nieuwe Codex-conversatie.

## Gebruik

Voorbeelden:

1. `Use $han-praktijkgericht-onderzoek. Ik heb een onderwerp maar nog geen goede onderzoeksvraag.`
2. `Use $han-praktijkgericht-onderzoek: han-h1 Help mij hoofdstuk 1 opzetten.`
3. `Use $han-praktijkgericht-onderzoek: han-review Beoordeel mijn H1-H3 alsof je mijn onderzoeksdocent bent.`

## Aliases

- han-intake
- han-h1
- han-h2
- han-h3
- han-broncheck
- han-review
- han-pipeline
- han-revisie
- han-word-ready

## Belangrijk

Deze suite helpt je met schrijven, structureren, aanscherpen en reviewen, maar verzint geen organisatiegegevens, bronnen, respondenten of resultaten. Als informatie ontbreekt, vraagt de suite daarnaar of markeert zij dit met `[VUL AAN: ...]`.

## Status

v0.1.0 richt zich op H1-H3 en produceert Word-ready Markdown. DOCX/PDF kan een latere uitbreiding zijn.
