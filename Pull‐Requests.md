# Pull-Request & Code-Review instructions

<!-- TOC -->
* [Pull-Request & Code-Review instructions](#pull-request--code-review-instructions)
  * [Reviewers](#reviewers)
  * [Pull request aanmaken](#pull-request-aanmaken)
  * [Mergen naar **Acceptance**-branch.](#mergen-naar-acceptance-branch)
  * [Mergen naar Main](#mergen-naar-main)
<!-- TOC -->

## Reviewers

De enige mensen in het bedrijf die mogen reviewen zijn:

- Sebastiaan
- Ryan
- Sander
- Marijn

## Pull request aanmaken
1. Eerst altijd Acceptance pullen
2. Merge conflicten lokaal oplossen
3. Vervolgens pushen
4. En de reviewer op de hoogte brengen

## Mergen naar **Acceptance**-branch.

1. Checken dat de merge -> **Acceptance**-branch gaat (niet naar **Main**-branch)
> 1. Kijken welke bestanden veranderd zijn.
> 2. Code regels overzien en controleren of er niet onverwachts ergens iets is veranderd.
3. Wanneer je de pull request accepteert, hou **Amplify** in de achtergrond draaiend om de build in de gaten te houden.
4. Als de build in **Amplify** faalt, graag gelijk erin duiken

Dan zijn er twee opties:
1. Als de code faalt -> terugkoppelen naar de engineer die de PR heeft gemaakt.
2. In Amplify bekijken welke packages of afhankelijkheden falen en proberen dit daar op te lossen.

## Mergen naar Main
Een keer vanuit **Acceptance**-branch -> **Main**-branch,
dit mag alleen door Sebas.

