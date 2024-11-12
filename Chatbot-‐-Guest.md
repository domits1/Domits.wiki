# Chatbot-integratie voor Domits - GitHub Wiki

Welkom bij de documentatie voor de Domits Chatbot! Dit document biedt een gedetailleerd overzicht van de functionele en technische aspecten van de ontwikkeling en implementatie van een LLM-gestuurde chatbot op het Domits-platform. Deze chatbot is ontwikkeld om gebruikers te ondersteunen bij hun reisplanningen en klantenservice-vragen, en maakt gebruik van ChatGPT van OpenAI. Dit project maakt deel uit van de bredere AWS-cloud infrastructuur van Domits.

---

## 5. Functionele en Technische Eisen voor LLM-integratie

### 5.1 Aanpak en Werkmethode

Om de functionele en technische eisen te definiëren, zijn kwalitatieve interviews en documentanalyses uitgevoerd. Deze aanpak hielp om specifieke eisen en strategische doelstellingen van de chatbot helder in kaart te brengen.

#### 5.1.1 Onderzoeksmethoden

**Interview met CEO:** Een diepgaand interview met Stefan Hopman, CEO van Domits, gaf inzicht in de vereisten voor een chatbot die aansluit op de visie van Domits.

**Documentenanalyse:** Interne documentatie en beleidsdocumenten boden inzicht in de AWS-architectuur en de technische eisen die nodig waren voor integratie.

**Technische Evaluatie:** Er werd een technische analyse uitgevoerd om te bepalen welke updates nodig waren om de LLM-technologie in de bestaande AWS-infrastructuur te integreren.

### 5.2 Functionele en Technische Eisen

#### 5.2.1 Functionele Eisen

1. **Interactiviteit en NLP:** De chatbot moet menselijke taal begrijpen en context behouden over meerdere interacties, wat zorgt voor een vloeiende gebruikerservaring.
2. **Personalisatie en Aanbevelingen:** De chatbot moet gepersonaliseerde reisaanbevelingen kunnen doen, afgestemd op gebruikersprofielen en voorkeuren.
3. **Doorverwijssysteem:** Bij complexe vragen moet de chatbot automatisch kunnen doorverwijzen naar een menselijke medewerker.

#### 5.2.2 Technische Eisen

1. **Integratie en Compatibiliteit:** De chatbot moet volledig compatibel zijn met de AWS-infrastructuur van Domits.
2. **Schaalbaarheid en Prestatie:** Het systeem moet piekbelastingen aan kunnen zonder prestatieverlies.
3. **Betrouwbaarheid en Onderhoudbaarheid:** De chatbot moet continu beschikbaar zijn, met minimale downtime en een eenvoudige onderhoudsstructuur.

---

## 6. Vergelijking van Beschikbare LLM-Technologieën

Er zijn drie vooraanstaande LLM’s vergeleken: **ChatGPT** van OpenAI, **Gemini** van Google en **Llama 3** van Meta. Ze zijn geëvalueerd op functionaliteit, kosten, implementatiegemak en schaalbaarheid.

### 6.1 Documentanalyse en Vergelijkingsmethode

**Documentanalyse:** De technische documentatie van de modellen bood inzicht in de functionele mogelijkheden, kosten en schaalbaarheid.

**Vergelijkingsmatrix:** Een matrix vergelijkt de modellen op criteria zoals function calling, kosten, schaalbaarheid en hostingvereisten.

### 6.2 Analyse en Keuze van het Meest Geschikte Model

Op basis van deze analyse is ChatGPT als meest geschikt bevonden, met name vanwege zijn uitgebreide functionaliteit, eenvoudige integratie en kostenstructuur.

---

## 7. Ontwerp en Implementatie van de LLM-Technologie

### 7.1 Onderzoeksmethoden

**Interviews en Documentanalyse:** De input van de CEO en documentanalyse hebben bijgedragen aan de uiteindelijke architectuur en keuze van technologieën, zoals Node.js, React en AWS voor de backend.

### 7.2 Backend- en Front-end-Implementatie

1. **Backend-implementatie:** De backend communiceert met de ChatGPT API en maakt gebruik van function calling om actuele gegevens van Domits op te halen.
2. **Opslag en Contextbeheer:** De chatbot onthoudt eerdere interacties door gegevens op te slaan in **DynamoDB**.
3. **Frontend:** De interface is gebouwd in React en ondersteunt vrije invoer en vooraf gedefinieerde berichten. Gebruikers kunnen interactief accommodaties bekijken in een tegels-layout.

---

## 8. Ontwerp van het Doorverwijssysteem

Het doorverwijssysteem maakt gebruik van **AWS WebSocket** en **AWS Lambda** voor real-time communicatie tussen gebruikers en medewerkers. Na vijf berichten kunnen gebruikers worden doorverwezen naar een menselijke medewerker, ondersteund door gegevensopslag in **DynamoDB**.

### 8.2 WebSocket-technologie en Lambda-functies

**Real-time Communicatie:** AWS WebSocket zorgt voor een continue verbinding tussen gebruiker en medewerker. AWS Lambda beheert taken zoals het opslaan van verbindingen, het verzenden van berichten en het afsluiten van verbindingen.

---

## 9. Evaluatie en Prestatiemeting

### 9.1 Persona-gebaseerde Tests en Prestatiemetingen

Er zijn persona-gebaseerde tests uitgevoerd om de prestaties van de chatbot te evalueren. De chatbot presteerde goed bij standaardvragen, hoewel optimalisatie nodig is voor complexere interacties. De gemiddelde responstijd van 6.21 seconden was binnen de gestelde marges.

### 9.2 Functionele en Technische Evaluatie

De chatbot voldoet aan de functionele eisen voor interactiviteit, personalisatie en doorverwijzing. Technisch gezien integreert de chatbot goed met de AWS-infrastructuur en voldoet hij aan de vereisten voor prestatie en schaalbaarheid.

---

## 10. Conclusie en Aanbevelingen

### 10.1 Conclusie

De implementatie van de ChatGPT-gestuurde chatbot biedt een solide basis voor Domits, met een gebruiksvriendelijke en schaalbare architectuur. ChatGPT bleek de meest geschikte technologie vanwege de functionele breedte, kostenefficiëntie en eenvoudige integratie.

### 10.2 Aanbevelingen

1. **Verdere Optimalisatie:** Verfijn de chatbot voor complexere gesprekken en optimaliseer de natuurlijke taalverwerking.
2. **Gebruikerstests:** Voer uitgebreide tests uit met een grotere groep gebruikers voor verdere optimalisatie.
3. **Schaalbaarheid en Monitoring:** Test de schaalbaarheid van de chatbot in een live-omgeving en stel monitoring in voor continue verbetering.

### 10.3 Aanbevelingen voor Toekomstig Onderzoek

1. **Verbetering van Conversatie Context:** Onderzoek naar contextmanagement kan de consistentie in lange gesprekken verbeteren.
2. **AI-Ethiek en Gebruikersvertrouwen:** Verder onderzoek naar gebruikersvertrouwen en AI-ethiek kan bijdragen aan meer klanttevredenheid.
3. **Automatisering van het Doorverwijssysteem:** Onderzoek naar automatische doorverwijzing kan de efficiëntie van de chatbot verbeteren.

Concluderend biedt de chatbot-implementatie een waardevolle ondersteuning op het Domits-platform, met potentieel voor verdere groei en verbetering.
