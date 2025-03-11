## Reviewers
- Sebastiaan
- Ryan

## Pull request aanmaken
1. Eerst altijd Acceptance pullen
2. Merge conflicten lokaal oplossen
3. Vervolgens pushen
4. En de reviewer op de hoogte brengen

## Mergen naar mergen naar acceptance.

1. Checken dat de merge -> acceptance gaat (niet naar Main)
> 1. Kijken welke bestanden veranderd zijn.
> 2. Code regels overzien en kijken dat er niet onverwachte plekken iets veranderd is.
3. Wanneer je de pull request Accepteerd, hou **Amplify** in de achtergrond draaiend om de build in de gaten te houden.
4. Als de build in **Amplify** faalt, graag gelijk erin duiken

Dan zijn er twee opties:
1. Of de code faalt -> terug koppelen naar de engineer die de PR heeft gemaakt
2. In Amplify zelf kijken welke packages o.i.d. falen en dit daar op proberen te lossen.


## Mergen naar Main
Een keer vanuit Acceptance -> Main,
dit mag alleen door Sebas.