Chatbot-integratie voor Domits - GitHub Wiki
Welkom bij de documentatie van de Domits Chatbot voor het Domits-platform! Deze pagina biedt een uitgebreide uitleg van de doelen, technische opzet, en kernfunctionaliteiten van de chatbot, die ontwikkeld is met een integratie van OpenAI's ChatGPT API. Deze informatie dient als referentie voor het onderhoud, optimalisaties en toekomstige uitbreidingen van de chatbot.

Overzicht van de Chatbot
De Domits Chatbot biedt ondersteuning aan gebruikers bij het plannen van reizen, beantwoorden van vragen, en het doen van gepersonaliseerde aanbevelingen. Door gebruik te maken van de natuurlijke taalverwerkingsmogelijkheden van ChatGPT, kan de chatbot op een menselijke en contextbewuste manier communiceren. De chatbot is ontworpen om naadloos te integreren met de bestaande AWS-infrastructuur van Domits en maakt gebruik van een schaalbare backend die zowel geautomatiseerde antwoorden als doorverwijzingen naar menselijke medewerkers mogelijk maakt.

Functionele en Technische Vereisten
Functionele Vereisten
Natuurlijke Taalverwerking (NLP): De chatbot gebruikt NLP om gebruikers op een natuurlijke manier te kunnen begrijpen en reageren. Dit zorgt voor vloeiende en consistente gesprekken.
Gepersonaliseerde Aanbevelingen: Gebaseerd op gebruikersprofielen en voorkeuren geeft de chatbot gerichte reisaanbevelingen. Dit is essentieel voor een persoonlijke gebruikservaring.
Doorverwijssysteem naar Medewerkers: Na vijf interacties met de chatbot kan de gebruiker automatisch worden doorverwezen naar een menselijke medewerker voor complexe vragen. Dit systeem waarborgt een vloeiende overgang naar menselijke ondersteuning wanneer nodig.
Technische Vereisten
Integratie met AWS Infrastructuur: De chatbot moet compatibel zijn met de bestaande AWS-omgeving van Domits, zodat API’s naadloos aansluiten op backend-systemen en databases.
Schaalbaarheid en Prestatie: Het systeem moet flexibel genoeg zijn om piekbelasting te kunnen dragen, bijvoorbeeld in vakantieperiodes, zonder dat de prestaties worden beïnvloed.
Beveiliging en Privacy: Het systeem voldoet aan GDPR-richtlijnen en implementeert maatregelen zoals data-encryptie en toegangscontrole om de privacy van gebruikers te beschermen.
Technische Opzet
De chatbot is gebouwd met de volgende technologieën om robuuste en schaalbare interactie te garanderen:

Backend: Node.js vormt de ruggengraat van de applicatie, waarbij het API-verzoeken beheert en communiceert met de ChatGPT API voor natuurlijke taalverwerking.
Frontend: De frontend is gebouwd in React en biedt een naadloze en gebruiksvriendelijke ervaring voor eindgebruikers.
Dataopslag: DynamoDB wordt gebruikt voor het opslaan van gesprekscontext, zodat gebruikers over meerdere sessies heen kunnen communiceren zonder verlies van informatie.
Real-Time Communicatie: AWS WebSocket-technologie zorgt voor snelle en betrouwbare communicatie tussen gebruikers en medewerkers, wat vooral essentieel is bij doorverwijzingen naar menselijke ondersteuning.
Kernfunctionaliteiten
1. ChatGPT API Integratie en Function Calling
De chatbot maakt gebruik van de OpenAI ChatGPT API, specifiek met behulp van de "function calling" functionaliteit. Met function calling kan de chatbot live data ophalen uit de Domits-database, zodat gebruikers niet alleen algemene antwoorden ontvangen, maar ook informatie die specifiek is voor hun vraag en de Domits-website.

Details van de Function Calling Integratie
Relevante Data Oproepen: Wanneer een gebruiker bijvoorbeeld vraagt naar beschikbare accommodaties, roept de chatbot de getAccommodations-functie aan. Deze functie haalt actuele gegevens over accommodaties op uit DynamoDB, zoals locatie, aantal kamers, prijs, en beschikbaarheid.

Technische Implementatie: In de backend, die is gebouwd met Node.js, wordt een functie geïmplementeerd die data van DynamoDB ophaalt op basis van de specifieke filters van de gebruiker (bijvoorbeeld locatie of prijsklasse). De data wordt vervolgens teruggestuurd naar de ChatGPT API, die deze verwerkt en in natuurlijke taal teruggeeft aan de gebruiker.

Voordelen van Function Calling: Dit zorgt ervoor dat de chatbot niet alleen gebruikmaakt van statische informatie, maar ook actuele, gepersonaliseerde informatie uit de database kan halen. Door deze setup kan de chatbot gebruiksvriendelijke en dynamische antwoorden genereren die specifiek zijn voor de gebruikerscontext binnen Domits.

2. Opslag en Gebruik van Gesprekscontext
Een belangrijk onderdeel van de chatbot is het vermogen om gesprekken te onthouden en context te behouden, zodat gebruikers een doorlopend gesprek kunnen voeren. Dit wordt mogelijk gemaakt door gebruik te maken van DynamoDB voor het opslaan van gespreksgeschiedenis.

Implementatiedetails
Context Retentie: Voor elke interactie wordt een unieke chat-ID aangemaakt, gekoppeld aan een tijdstempel en de inhoud van elk bericht. Dit zorgt ervoor dat alle gesprekken in chronologische volgorde kunnen worden opgeslagen en opgehaald.

Opslag in DynamoDB: DynamoDB, een NoSQL-database, ondersteunt snelle en schaalbare opslag van de conversatiegegevens. Elk bericht bevat parameters zoals:

PK (Partition Key): De unieke identificatie van de gebruiker of het gesprek.
SK (Sort Key): Het tijdstempel, waardoor berichten in volgorde worden opgeslagen.
Message: De inhoud van het bericht (tekst of metadata).
Role: Een indicatie of het bericht van de gebruiker of van de chatbot komt.
Continuïteit over Sessie: Wanneer een gebruiker opnieuw inlogt, kan de chatbot de volledige chatgeschiedenis ophalen op basis van de chat-ID en tijdstempels. Dit zorgt ervoor dat gebruikers hun interactie kunnen voortzetten zonder verlies van context, wat de gebruikerservaring enorm verbetert.

Implementatie van Gesprekshistorie in React: Met behulp van de useEffect-hook in React wordt de chatgeschiedenis automatisch geladen bij het terugkeren van de gebruiker. De chat-ID wordt lokaal opgeslagen in de browser, zodat de geschiedenis consistent beschikbaar is en gesynchroniseerd kan worden met DynamoDB.

3. Gebruikersinterface en Visuele Presentatie van Accommodaties
De gebruikersinterface is ontworpen om de interactie met de chatbot eenvoudig en intuïtief te maken. Er zijn verschillende manieren waarop gebruikers kunnen communiceren, afhankelijk van hun voorkeur en vraagtype.

Technische Details van de Gebruikersinterface
Vrije Tekstinvoer en Vooraf Gedefinieerde Berichten: Gebruikers kunnen handmatig hun vraag typen of gebruikmaken van vooraf gedefinieerde berichten die aansluiten op veelgestelde vragen. Dit helpt gebruikers die misschien niet zeker weten hoe ze hun vraag moeten formuleren.

Presentatie van Accommodaties: Een unieke functie van de chatbot is het vermogen om accommodaties visueel te presenteren in een tegels-layout. Wanneer een gebruiker naar beschikbare accommodaties vraagt, presenteert de chatbot de resultaten als tegels die de volgende informatie bevatten:

Afbeelding: Een afbeelding van de accommodatie.
Titel: De naam van de accommodatie.
Beschrijving: Een korte beschrijving van de accommodatie.
Belangrijke Kenmerken: Informatie zoals locatie, aantal badkamers, en maximale capaciteit.
Responsive Design: De tegels zijn ontworpen om zich automatisch aan te passen aan het schermformaat, of het nu gaat om een desktop, tablet, of smartphone. Dit wordt mogelijk gemaakt door CSS media queries in React, waardoor de gebruikerservaring consistent blijft, ongeacht het apparaat.

Dynamische Interface in React: React houdt de gebruikersinput en gespreksgeschiedenis bij in het geheugen, wat betekent dat de gehele chatinterface in real-time wordt bijgewerkt. Dit zorgt voor een vloeiende ervaring waarbij de gebruiker niet hoeft te wachten op updates van de backend.

4. Doorverwijssysteem naar Medewerkers
Voor complexere vragen of ondersteuning is de chatbot uitgerust met een doorverwijssysteem, waarmee gebruikers na vijf interacties de optie krijgen om met een medewerker te spreken. Dit systeem is gebouwd met AWS WebSocket-technologie en AWS Lambda-functies.

Implementatie van het Doorverwijssysteem
Real-Time Communicatie met WebSocket: Het doorverwijssysteem maakt gebruik van AWS WebSocket om een permanente verbinding te onderhouden tussen de gebruiker en het platform. Deze technologie maakt het mogelijk dat beide partijen (de gebruiker en de medewerker) direct berichten kunnen uitwisselen zonder dat telkens een nieuw verzoek hoeft te worden verstuurd, wat zorgt voor een naadloze en directe communicatie.

Backend-logica met AWS Lambda: Specifieke AWS Lambda-functies beheren de backend-logica voor het doorverwijssysteem. Dit omvat:

Connectie Opslaan: Elke keer dat een gebruiker verbinding maakt, slaat een Lambda-functie de verbindingsgegevens op in DynamoDB. Dit zorgt ervoor dat de juiste medewerker aan de juiste gebruiker gekoppeld kan worden wanneer een doorverwijzing nodig is.
Berichten Verwerken: Wanneer de gebruiker kiest om met een medewerker te praten, stuurt een Lambda-functie het bericht via de WebSocket-verbinding door naar de juiste medewerker. Dit zorgt ervoor dat het gesprek in real-time verloopt.
Verbinding Beëindigen: Als de gebruiker of medewerker het gesprek beëindigt, verwijdert een Lambda-functie de verbindingsgegevens uit DynamoDB. Dit voorkomt dat onnodige verbindingen actief blijven en zorgt voor een gestructureerde beëindiging van de chat.
Gebruikersinterface voor Medewerkers: Medewerkers ontvangen inkomende gesprekken in een overzicht, waarin alle actieve chats worden weergegeven. Wanneer een nieuwe gebruiker doorverwezen wordt, verschijnt dit als een nieuwe chatoptie in hun interface. De medewerker kan op de chat klikken om de communicatie voort te zetten. Hierdoor kunnen meerdere gesprekken tegelijk beheerd worden, wat vooral nuttig is tijdens drukke periodes.

Bevestiging en Privacy-Instellingen: Voordat de doorverwijzing plaatsvindt, krijgt de gebruiker de mogelijkheid om te kiezen of ze verder willen gaan met een medewerker en of hun gesprekken mogen worden opgeslagen. Dit is volledig GDPR-compliant en biedt de gebruiker controle over hun gegevens.

Evaluatie en Testen
De chatbot werd getest in een gecontroleerde omgeving om te beoordelen hoe goed hij voldoet aan de functionele en technische eisen. Dit gebeurde via:

Persona-gebaseerde Tests: Er werden tests gedaan met gesimuleerde gebruikersprofielen om de chatbot te evalueren op gebieden zoals personalisatie en doorverwijzing naar medewerkers.
Functionele Tests: De basisfunctionaliteiten zoals NLP, gesprekscontext, en doorverwijzing werden getest om te verifiëren of de chatbot voldoet aan de gestelde eisen.
Prestatiemetingen: Responstijden en betrouwbaarheid werden gemeten in verschillende scenario's om zeker te stellen dat de chatbot in piekperiodes kan presteren zonder vertraging.
Aanbevelingen voor Toekomstige Ontwikkelingen
Contextbeheer Optimaliseren: Er is ruimte om de context van langere en complexere gesprekken beter te beheren. Dit kan bijvoorbeeld door verder te trainen op Domits-specifieke data.
Automatische Doorverwijzing op Basis van Vraag Complexiteit: Onderzoek kan gedaan worden naar de mogelijkheid voor automatische detectie van complexe vragen die doorverwezen moeten worden.
Schaalbaarheid Testen in Live Omgeving: Om piekbelastingen beter aan te kunnen, wordt aanbevolen om het systeem te testen in een live-omgeving om eventuele knelpunten vroegtijdig te identificeren.
