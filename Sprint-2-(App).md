**Domits sprint #2 (App)**
* [Sprint #1](https://github.com/domits1/Domits/wiki/Sprint-1-(Web))

***


**Sprint doel:**
* Het succesvol implementeren van een gebruikersvriendelijke boeking functie (Hamza) en onboarding (Chahid) voor de host in de app van Domits, dynamische content vanuit de database (Sebastiaan) en een implementatie van de dashboard voor host (Chahid) en guest (Hamza). De homepage krijgt een search/filter (Kacper) mogelijkheid. Mogelijk met de eerste betaling (Muhammed). Begin aan chat (Gianni) en fixes aan de webversie en profile/user management  (Quinten).
* iOS TestFlight + Play Store interne test live.

**Extra (kleinere) doelen:**
* De revenue tool wordt geoptimaliseerd, de database wordt aangevuld en alle static pages staan live. Daarnaast onderzoek doen naar [AWS messaging](https://aws.amazon.com/messaging/), [SQS](https://aws.amazon.com/sqs/), [SNS](https://aws.amazon.com/sns/), [SES](https://aws.amazon.com/ses/) voor sprint 3.

**Sprint doel UX/UI:**
* Optimalisaties van ontwerpen obv pijnpunten en resultaten van usability testing. Daarnaast optimalisaties en uitbreiding van de app en chat.
* Customer journey
* Employee journey (zie [Sprint #1](https://docs.google.com/document/d/1NAe5AK5Bsn_TS0pV8CxMd6TuN6jggnRq315RlekYZcA/edit))


**Sprint duur: **
* 27 februari 2024 tot 12 maart 2024 ( 2 weken )
* Sprint planning meeting:
* 20 februari 2024 
* Sprint doel voorleggen
* Samen bepalen welke backlog items meegenomen worden (issues)
* Taakverdeling obv issues
* Definition of done vaststellen (per issue?)


**Sprint review:**
* 12 maart 2024
* Duur van de review = 1 tot 2 uur
* Alle stakeholders aanwezig
* Agenda sprint review:
* Introductie met sprintdoel
* Presentatie voltooide items en demonstratie nieuwe functie
* Bespreking items die niet voltooid zijn en waarom
* Feedback en reflectie
* Aanpassingen bespreken voor volgende sprint (retrospective)
* Documentatie Lambda S3, DynamoDB, CloudWatch. 
* Lambda functie werkt half, data pipeline tussen S3 en dynamoDB werkt nog niet. 
* Host dashboard is semi af, mist settings nog. 
* Guest dashboard staat de front-end er, functioneel nog niet. 
* Boekingsproces staat bijna volledig. 
* Homepage front-end staat, functioneel nog niet.
* Issue uitschrijven connectie Lambda + DynamoDB van test naar deploy.
* Onboarding host nog niet aan begonnen.
* Profile management is niet meegenomen in sprint.
* Testbetaling is gedaan. Wat is er nodig voor een echte betaling?

**Sprint retrospective**
* Workflow app development: iOS + Android
* Maken tijdens leren. 
* Kennisniveau AWS Business Logic voor alle developers. Wekelijks presentatie eigen component.
* Guest veranderen naar Traveller.
* Hulp vragen gaat goed!
* Lambda >  2 backends. Synchronisatie backends API’s onderzoek.

**UX/UI:**
* Testing alleen web. 
* Sprint milestones
* App: Host dashboard + onboarding host
* App: Guest dashboard + booking process

**Verdeling team**
* Kacper - App: Search & discoverability / searchmaster
* Muhammed - Payments / (app?)
* Sebastiaan - Database / App development / Gitmaster
* Chahid - App development / Onboarding host + dashboard host (ondersteunen payments?)
* Quinten - Web: boekingsproces + account user profile mgmt
* Gianni - Web - chat begin
* Hamza - Lead app development / Bookingsproces + guest dashboard
* Hisjaam - Design, customer journey
* Leila - Design - customer journey
* Diam - Design, employee journey
* Test developer 

**Sprint issues backlog**
* Zie [Github projects](https://github.com/orgs/domits1/projects/4)

**Extra mogelijkheden:**
* - Partners
* - Compare Domits
* - Research:
* - Status. Customer satisfaction score (CSAT). 
* - Time to onboard employees.
* - First response time (chat). 
* - Employment contract updates resolution time.
* - Improve DB + sitemap
* - Improve business logic: https://github.com/domits1/Domits/wiki/AWS-Business-Logic 
* - Improve solution architecture