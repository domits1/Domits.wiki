ere's the updated version of the HostChatbot wiki guide in GitHub-friendly Markdown:

markdown
Copy code
# HostChatbot Documentation

## Overview

The **HostChatbot** is a feature designed for hosts to interact with the Domits platform efficiently. It supports multiple functionalities, including answering FAQs, listing accommodations, and integrating voice input and Polly speech synthesis for enhanced user experience.

## Project Structure

src/ ├── components/ │ ├── HostChatbot/ │ │ ├── HostChatbot.js │ │ ├── hostchatbot.css │ │ ├── AccommodationTile.js │ └── hooks/ │ ├── useChatHistory.js │ ├── useChatToggle.js │ ├── useFetchData.js │ ├── usePollySpeech.js │ ├── useUserDetails.js │ ├── useVoiceInput.js └── UserContext.js

markdown
Copy code

## Key Components

### 1. HostChatbot.js
The main chatbot component that handles user interaction, API calls, and state management.

#### Features:
- Fetch accommodations and FAQs
- Render accommodation tiles
- Support for voice input and Polly speech synthesis
- Chat history download and print options

---

### 2. AccommodationTile.js
A reusable component to display individual accommodations.

#### Features:
- Slick slider for image display
- Accommodation details like title, city, bathrooms, and guest amount

---

### 3. Hooks
Custom hooks to modularize logic:

- **useChatHistory.js**: Handles downloading and printing chat history.
- **useChatToggle.js**: Manages chat toggle state.
- **useFetchData.js**: Fetches accommodations and FAQs.
- **usePollySpeech.js**: Integrates Amazon Polly for speech synthesis.
- **useUserDetails.js**: Fetches and sets user details.
- **useVoiceInput.js**: Handles voice-to-text input using the browser's SpeechRecognition API.

## API Endpoints

### Fetch Accommodations
- **URL**: `https://ms26uksm37.execute-api.eu-north-1.amazonaws.com/dev/FetchAccommodation`
- **Method**: `POST`
- **Payload**:
  ```json
  {
    "OwnerId": "USER_ID"
  }
Fetch All Accommodations
URL: https://cbh7zhdwt9.execute-api.eu-north-1.amazonaws.com/default/General-Messaging-AiAssistent-Production-Read-AllAccomodations
Method: POST
Fetch FAQ
URL: https://lsenj0sq47.execute-api.eu-north-1.amazonaws.com/default/General-Help-Production-Read-Faqlist
Method: GET
Key Functionalities
Accommodations Handling
Fetch User Accommodations: Automatically fetches a host's accommodations based on their user ID.
Fetch All Accommodations: Displays all available accommodations in the system.
FAQs
Uses string similarity to match user queries to FAQs.
Voice Input
Captures user input via voice and converts it to text.
Polly Speech
Converts bot responses to audio using Amazon Polly.
How to Run the Project
Clone the repository:

bash
Copy code
git clone https://github.com/your-repo/hostchatbot.git
cd hostchatbot
Install dependencies:

bash
Copy code
npm install
Start the development server:

bash
Copy code
npm start
Common Issues
Voice Input Not Working:

Ensure you're using a Chromium-based browser like Chrome.
No Accommodations Found:

Verify the API is returning data in the correct format.
Polly Speech Errors:

Ensure the AWS Polly API credentials and endpoint are configured properly.
Contribution Guide
Fork the repository.

Create a feature branch:

bash
Copy code
git checkout -b feature-name
Commit your changes:

bash
Copy code
git commit -m "Add new feature"
Push your branch and create a pull request.

License
This project is licensed under the MIT License. See the LICENSE file for more details.

vbnet
Copy code

Copy this to your GitHub repository's README.md or wiki section for clear and structured documentation. Let me know if further customization is needed!

