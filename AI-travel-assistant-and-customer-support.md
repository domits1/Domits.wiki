* [Web Guest Messaging: AI Assistant main](https://github.com/domits1/Domits/issues/443)
* [Presentation Web Guest Messaging: AI Travel Assistant](https://docs.google.com/presentation/d/1wzmVfp6vzGBkio572tQSVY1A79F7Ii-g5jgNHLFtH1U)

# Domits LLM-Gestuurde Chatbot - Technische Documentatie

Welkom bij de technische documentatie voor de LLM-gestuurde chatbot van Domits. Dit document biedt een uitgebreide uitleg over de architectuur, de technische keuzes en de code-implementatie, zodat nieuwe ontwikkelaars snel inzicht krijgen in de werking van de chatbot en hoe deze is geïntegreerd in de bestaande AWS-infrastructuur van Domits.

## Overzicht van de Documentatie
1. [Functionele en Technische Eisen](#functionele-en-technische-eisen)
2. [Architectuur en Technologieën](#architectuur-en-technologieën)
3. [Backend-Implementatie](#backend-implementatie)
4. [Frontend-Implementatie](#frontend-implementatie)
5. [Opslag van Chatberichten in DynamoDB](#opslag-van-chatberichten-in-dynamodb)
6. [Doorverwijssysteem voor Menselijke Assistentie](#doorverwijssysteem-voor-menselijke-assistentie)
7. [Prestatiemeting en Optimalisatie](#prestatiemeting-en-optimalisatie)
8. [Aanbevelingen en Toekomstige Uitbreidingen](#aanbevelingen-en-toekomstige-uitbreidingen)

---

## Functionele en Technische Eisen

### Functionele Eisen
De LLM-gestuurde chatbot van Domits is ontworpen met de volgende functionele eisen:

- **Natuurlijke Taalverwerking**: De chatbot moet menselijke taal begrijpen en verwerken voor vloeiende interacties.
- **Personalisatie**: Op basis van gebruikersprofielen en eerdere interacties moet de chatbot gepersonaliseerde reisaanbevelingen kunnen geven.
- **Doorverwijzing naar Menselijke Assistentie**: Bij complexe vragen of verzoeken kan de chatbot gebruikers doorverwijzen naar een menselijke medewerker.
- **Herinnering van Chatgeschiedenis**: De chatbot moet in staat zijn om eerdere interacties met gebruikers te onthouden om context te behouden en een consistente ervaring te bieden.

### Technische Eisen
Om deze functionaliteiten mogelijk te maken, is de volgende technische infrastructuur vereist:

- **AWS Cloud Integratie**: Compatibiliteit met de bestaande AWS-cloudomgeving van Domits.
- **Schaalbaarheid**: Het systeem moet schaalbaar zijn om periodes van hoge gebruiksactiviteit op te vangen zonder in te boeten op snelheid of prestaties.
- **Betrouwbaarheid en Onderhoudbaarheid**: Het systeem moet hoge beschikbaarheid en betrouwbaarheid garanderen, en eenvoudig te onderhouden en updaten zijn.
- **Beveiliging en Privacy**: Gegevens moeten veilig worden opgeslagen en gebruikers moeten expliciet toestemming geven voor gegevensopslag.

---

## Architectuur en Technologieën

### Overzicht van de Architectuur
De chatbot maakt gebruik van een **Node.js backend** die communiceert met de **ChatGPT API** van OpenAI, en een **React frontend** die de gebruikersinterface verzorgt. Voor gegevensopslag, schaalbaarheid en real-time communicatie is gekozen voor de volgende AWS-diensten:
- **AWS Lambda**: Voor serverloze backend-logica.
- **AWS DynamoDB**: Voor de opslag van chatberichten en gebruikerscontext.
- **AWS WebSocket**: Voor real-time communicatie tussen gebruikers en menselijke medewerkers in het doorverwijssysteem.

### Technologieën in gebruik
- **Node.js**: Backend scripting en API-interactie.
- **React**: Voor een intuïtieve gebruikersinterface en data-binding.
- **AWS DynamoDB**: NoSQL-database voor opslag van chatdata.
- **AWS Lambda**: Voor serverloze functies in de backend.
- **OpenAI ChatGPT API**: NLP-mogelijkheden voor de chatbot.

---

## Backend-Implementatie

De backend is ontwikkeld in **Node.js** en is verantwoordelijk voor:
1. **Communicatie met de ChatGPT API**: Stuurt de gebruikersvraag naar ChatGPT en verwerkt het antwoord.
2. **Function Calling**: Roepen van specifieke functies op basis van gebruikersvragen om data op te halen uit de interne database van Domits.
3. **Opslag van Chatdata**: Slaat de interacties van gebruikers met de chatbot op in DynamoDB voor contextbehoud.

### 1. Communicatie met de ChatGPT API
Wanneer de gebruiker een vraag stelt, stuurt de backend een JSON-object naar de ChatGPT API. Hieronder een voorbeeld van een POST-verzoek naar de API in Node.js:

[CODE]
![image](https://github.com/user-attachments/assets/3803de4d-f2d6-470a-82fc-90190dea6e80)


- **`chatContext`** wordt gebruikt om de conversatiegeschiedenis te behouden voor contextbewuste antwoorden.

### 2. Function Calling - Data ophalen uit DynamoDB
Met **function calling** kan de chatbot interne functies aanroepen om data uit DynamoDB te halen, zoals actuele beschikbaarheid van accommodaties. Een voorbeeld van de `getAccommodations`-functie:

[CODE]
![image](https://github.com/user-attachments/assets/16b2caaf-b5cd-4d2b-813a-4690e91f4a23)


- **Beschrijving**: Wanneer de chatbot deze functie aanroept, haalt het een lijst van accommodaties op die voldoen aan de criteria die de gebruiker heeft gespecificeerd.

---

## Frontend-Implementatie

De frontend is ontwikkeld in **React** en biedt een gebruiksvriendelijke en interactieve interface voor gebruikers om te communiceren met de chatbot.

### 1. Chat Interface
De chatinterface ondersteunt zowel vrije invoer van gebruikers als vooraf gedefinieerde opties:
- **Vrije invoer**: Voor flexibele en gedetailleerde vragen.
- **Vooraf gedefinieerde berichten**: Gebruikers kunnen snel standaardvragen selecteren.

**Code voor invoerbeheer in React**:

[CODE]
![image](https://github.com/user-attachments/assets/407cab7c-0b88-41a2-a768-6f5abd5eb2f9)

- **Chatgeschiedenis**: De berichten van de gebruiker en chatbot worden bijgehouden in `chatHistory`, wat zorgt voor een doorlopende conversatie.

### 2. Visuele Presentatie van Accommodaties
Wanneer gebruikers om beschikbare accommodaties vragen, worden deze in een tegelvormige lay-out gepresenteerd, inclusief afbeeldingen en beschrijvingen.

[CODE]
![image](https://github.com/user-attachments/assets/41134020-da28-437d-b3d0-a7f912a004ab)

- **Automatische Aanpassing**: Layout past zich aan het schermformaat aan voor mobiele en desktopgebruikers.

---

## Opslag van Chatberichten in DynamoDB

Chatgeschiedenis wordt opgeslagen in **AWS DynamoDB** om ervoor te zorgen dat de context van eerdere interacties behouden blijft. De structuur in DynamoDB is als volgt:

- **Partition Key (PK)**: Identificeert de gebruiker of het gesprek.
- **Sort Key (SK)**: Tijdstempel om berichten chronologisch te ordenen.
- **Bericht en Rol**: De inhoud van het bericht en of het afkomstig is van de gebruiker of chatbot.

**Codevoorbeeld van het opslaan van een bericht**:

[CODE]
![image](https://github.com/user-attachments/assets/293dd3ee-ee5d-48a6-a19d-8f766d6f8682)

- **Gebruik van PK en SK**: Deze structuur maakt het mogelijk om eerdere conversaties snel en efficiënt op te halen voor een doorlopende gebruikerservaring.

---

## Doorverwijssysteem voor Menselijke Assistentie

De chatbot heeft een **doorverwijssysteem** dat na elke vijf berichten de gebruiker de optie biedt om doorverwezen te worden naar een medewerker. Dit systeem maakt gebruik van **AWS WebSocket** voor real-time communicatie en **AWS Lambda** voor het beheer van de verbindingen en berichten.

Voor de medewerker is het dashboard te bereiken via /employeechat.
Voor de gebruiker is de livechat te bereiken in de normale chatwidget.

### WebSocket en Lambda-Integratie

![image](https://github.com/user-attachments/assets/148f3204-83c3-4687-b39e-6d9886e31857)

1. **Verbinding opslaan in DynamoDB**: Slaat de WebSocket-verbinding op zodat de gebruiker en medewerker verbonden kunnen worden.
2. **Berichten verzenden**: Berichten worden via WebSocket verzonden zodra de gebruiker kiest voor menselijke assistentie.
3. **Verbinding verbreken**: Beëindigt de sessie en verwijdert de verbinding uit DynamoDB.

**Codevoorbeeld van het opslaan van een WebSocket-verbinding**:

[CODE]
![image](https://github.com/user-attachments/assets/79badf9d-7b9a-4bfd-9b7b-3832331ed99b)

---

## Prestatiemeting en Optimalisatie

### Prestatiemetingen
De prestatiemeting heeft aangetoond dat:
- **Eenvoudige vragen** snel worden verwerkt (2-6 seconden).
- **Complexere vragen** een langere responstijd hebben (9-10 seconden).

### Optimalisatiestrategieën
1. **Verbeteren van antwoorden op complexe vragen**: Verder trainen op Domits-specifieke data.
2. **Uitgebreide gebruikerstests**: Testen met bredere gebruikersgroepen om optimalisatiepunten op te sporen.

---

## Aanbevelingen en Toekomstige Uitbreidingen

### Aanbevelingen
- **Optimalisatie van conversaties met complexere context**.
- **Uitgebreide schaalbaarheidstests in productieomgeving**.
- **Onderzoek naar automatische doorverwijzing bij complexe vragen**.

### Toekomstige Uitbreidingen
- **Automatische doorverwijzing**: Implementeren van AI-logica die automatisch herkent wanneer een vraag een menselijke assistentie vereist.
- **Uitbreiding van contextmanagement**: Verbeterde mogelijkheden om langere en complexere gesprekken te beheren voor een nog rijkere gebruikerservaring.

---

Door de bovenstaande implementatie-instructies te volgen, kunnen ontwikkelaars deze LLM-gestuurde chatbot onderhouden en verder uitbreiden, zodat deze aan de groeiende behoeften van Domits kan blijven voldoen.

