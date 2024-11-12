* [Web Guest Messaging: AI Assistant main](https://github.com/domits1/Domits/issues/443)
* [Presentation Web Guest Messaging: AI Travel Assistant](https://docs.google.com/presentation/d/1wzmVfp6vzGBkio572tQSVY1A79F7Ii-g5jgNHLFtH1U)

# LLM-Gestuurde Chatbot voor Domits

## Inleiding
Dit document biedt een gedetailleerde uitleg van de door ons ontwikkelde Large Language Model (LLM)-gestuurde chatbot voor de website van Domits. De chatbot is ontworpen om gebruikers te ondersteunen bij hun reisplanning, gepersonaliseerde aanbevelingen te geven, en gebruikers automatisch door te verwijzen naar menselijke assistentie wanneer nodig.

We behandelen de functionele en technische aspecten van de chatbot en de gemaakte ontwerpkeuzes binnen de AWS-infrastructuur. Dit document dient als leidraad voor nieuwe ontwikkelaars om snel vertrouwd te raken met de architectuur en de technische implementatie van de chatbot.

---

## Functionele Eisen

### 1. Interactiviteit en Natuurlijke Taalverwerking
- **Doel**: Gebruikers moeten op een natuurlijke wijze kunnen communiceren.
- **Implementatie**: ChatGPT (GPT-3.5) is gekozen voor zijn natuurlijke taalverwerkingscapaciteiten en function-calling mogelijkheden, waardoor dynamische data kan worden opgevraagd.

### 2. Personalisatie en Aanbevelingen
- **Doel**: De chatbot biedt gepersonaliseerde aanbevelingen op basis van gebruikersprofielen en voorkeuren.
- **Implementatie**: Met behulp van "function calling" worden dynamische, gepersonaliseerde gegevens opgehaald uit DynamoDB.

### 3. Doorverwijssysteem
- **Doel**: Voor complexe vragen kan de chatbot gebruikers doorverwijzen naar een menselijke medewerker.
- **Implementatie**: AWS WebSocket-technologie in combinatie met Lambda-functies biedt real-time communicatie tussen gebruiker en medewerker.

---

## Technische Architectuur

### 1. Integratie en Compatibiliteit
De chatbot is ontwikkeld op basis van een AWS-gebaseerde infrastructuur met DynamoDB voor gegevensopslag en AWS Lambda voor serverloze functies. API-integraties zorgen voor een soepele verbinding met de backend-systemen.

### 2. Schaalbaarheid en Prestatie
Door gebruik te maken van serverloze architecturen zoals AWS Lambda en DynamoDB kan de infrastructuur automatisch schalen tijdens piekbelasting, bijvoorbeeld tijdens vakantieboekingen.

### 3. Betrouwbaarheid en Onderhoudbaarheid
De volledige architectuur is schaalbaar, onderhoudsvriendelijk en biedt redundantie, wat een hoge beschikbaarheid garandeert met minimale downtime.

---

## Ontwerp en Implementatie

### Backend
De backend is ontwikkeld in **Node.js** en maakt verbinding met de **ChatGPT API**. De belangrijkste onderdelen zijn:
- **Communicatie met ChatGPT API**: JSON-gegevens worden verzonden naar de API voor een intelligente respons.
- **Function Calling**: Dit systeem maakt het mogelijk om dynamische gegevens op te halen uit DynamoDB.
  - **Voorbeeld**: Functie `getAccommodations` wordt aangeroepen wanneer de gebruiker specifieke accommodatie-informatie opvraagt.
  
### Opslag en Hergebruik van Chatberichten
Chatberichten worden opgeslagen in **DynamoDB** met een unieke `chatID` en tijdstempel, waardoor de chatcontext behouden blijft voor een consistente gebruikerservaring.
- **DynamoDB Structuur**:
  - `PK`: Identificeert de gebruiker.
  - `SK`: Tijdstempel voor chronologische ordening.
  - `Message` en `Role`: Houdt berichten en afzender (gebruiker/bot) bij.

### Front-end Implementatie
De front-end is ontwikkeld in **React** voor een responsieve en interactieve ervaring.
- **Chat Interface**: Ondersteunt vrije tekstinvoer en vooraf gedefinieerde vragen.
- **Accommodatie-weergave**: Accommodaties worden visueel gepresenteerd in een tegelvormige lay-out, inclusief afbeeldingen en beschrijvingen.

### Doorverwijssysteem
Gebruikt **AWS WebSocket** en **AWS Lambda** voor een naadloze overgang naar menselijke assistentie:
- **WebSocket-technologie**: Maakt real-time communicatie mogelijk.
- **Lambda-functies**:
  - **Connectie opslaan**: Verbindt gebruiker en medewerker.
  - **Berichten verzenden**: Zendt berichten tussen gebruiker en medewerker.
  - **Verbinding verbreken**: Beëindigt de verbinding en verwijdert deze uit DynamoDB.

---

## Evaluatie en Optimalisatie

### Persona-gebaseerde Tests
Tests zijn uitgevoerd met verschillende persona’s om de chatbot te evalueren:
1. **Emma** (vakantieplanner) – Succesvolle aanbevelingen en accommodatie-informatie.
2. **David** (backpacker) – Goed opgebouwd reisschema en gedetailleerde informatie.
3. **Lisa** (betalingsvragen) – Verbeterpunten gevonden in het doorverwijzingsproces.

### Prestatiemetingen
Uitgevoerde tests toonden aan dat:
- **Gemiddelde responstijd** voor eenvoudige vragen tussen de 2-6 seconden ligt.
- **Complexe vragen** langer duren, gemiddeld rond de 9-10 seconden.

---

## Conclusie en Aanbevelingen

### Conclusie
De huidige architectuur en ontwerpkeuzes maken de chatbot klaar voor een verdere ontwikkeling en optimalisatie. Door het gebruik van ChatGPT en een AWS-gebaseerde architectuur wordt een sterke basis gelegd voor schaalbare en betrouwbare AI-functionaliteit op het Domits-platform.

### Aanbevelingen
1. **Optimalisatie voor complexere interacties**: Verdere training van het model op Domits-specifieke data.
2. **Uitgebreide gebruikerstests**: Test met bredere gebruikersgroepen om de UX verder te verfijnen.
3. **Schaalbaarheid en Monitoring**: Continue monitoring instellen om proactief in te spelen op prestaties en betrouwbaarheid.

Door deze richtlijnen en inzichten te volgen, kan het Domits-platform verder worden geoptimaliseerd en kan de chatbot op lange termijn een positieve impact maken op de klanttevredenheid en operationele efficiëntie.

---

**Bijlage en Referenties**
- Bijlage 1: Interview CEO
- Bijlage 2: DynamoDB-structuur
- Bijlage 3: Codevoorbeelden Backend
- Bijlage 4: Persona-testresultaten
- [OpenAI API Documentation](https://beta.openai.com/docs/)
- [AWS Documentation](https://docs.aws.amazon.com/)

