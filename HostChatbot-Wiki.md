
Table of Contents
[Overview](https://github.com/domits1/Domits/wiki/_new#overview)

[Features](https://github.com/domits1/Domits/wiki/_new#features)

[Accommodation Management](https://github.com/domits1/Domits/wiki/_new#1-accommodation-management)

[FAQ Support](https://github.com/domits1/Domits/wiki/_new#2-faq-support)

[Voice Functionality](https://github.com/domits1/Domits/wiki/_new#3-voice-functionality)

[PDF Upload](https://github.com/domits1/Domits/wiki/_new#4-pdf-upload)

[Chat History](https://github.com/domits1/Domits/wiki/_new#5-chat-history)

[Hooks Used](https://github.com/domits1/Domits/wiki/_new#hooks-used)

[APIs and Endpoints](https://github.com/domits1/Domits/wiki/_new#apis-and-endpoints)

[Known Issues and Solutions](https://github.com/domits1/Domits/wiki/_new#known-issues-and-solutions)

[Future Improvements](https://github.com/domits1/Domits/wiki/_new#future-improvements)



Overview
The HostChatbot is designed to assist hosts on the Domits platform. It enables seamless interaction through an intuitive chat interface. The chatbot supports text-based and voice-based interactions, allowing users to:

Retrieve and manage accommodation data.
Get answers to frequently asked questions (FAQs).
Upload and extract text from PDFs.
Download or print chat history.
Features
1. Accommodation Management
List accommodations associated with the user.
Display all available accommodations.
Interactive accommodation tiles showing:
Title
City
Bathrooms
Guest capacity
Clicking an accommodation tile redirects to its details page.
2. FAQ Support
Retrieve FAQ data from the backend.
Match user input with FAQ questions using string similarity.
Provide structured question-answer responses in the chat interface.
3. Voice Functionality
Text-to-Speech: Users can listen to chatbot responses.
Speech-to-Text: Users can interact via voice input.
Integrated with Amazon Polly for text-to-speech.
4. PDF Upload
Extract text from uploaded PDF files.
Validate:
File size (limit: 5 MB).
Character count (limit: 200 characters).
Maximum pages to process (limit: 5 pages).
5. Chat History
Download: Export chat history as a .txt file.
Print: Print chat history with a structured layout.
Hooks Used
1. useFetchData
Manages API calls to fetch accommodation and FAQ data:

fetchAccommodations(userId): Fetches accommodations for the logged-in user.
fetchAllAccommodations(): Fetches all available accommodations.
fetchFAQ(): Retrieves FAQ data.
2. usePollySpeech
Handles text-to-speech functionality:

Converts chatbot responses into audio using Amazon Polly.
3. useVoiceInput
Processes voice input from the user:

Uses the browser's Web Speech API for speech-to-text conversion.
4. useChatToggle
Toggles the visibility of the chat window:

Automatically opens the chat on the dashboard for first-time users.
5. useChatHistory
Manages chat history functionality:

Download chat history.
Print chat history.
APIs and Endpoints
Accommodation Management
FetchAccommodations: POST /FetchAccommodation
Retrieves accommodations for the current user.
FetchAllAccommodations: POST /Read-AllAccomodations
Fetches all accommodations in the database.
FAQ
FetchFAQ: GET /Read-Faqlist
Retrieves a list of frequently asked questions.
Text-to-Speech
PollySpeech API: POST /PollySpeech
Generates audio for chatbot responses using Amazon Polly.
Known Issues and Solutions
1. Accommodation Tile Redirection
Problem: Clicking on an accommodation tile leads to a blank page with a browser compatibility warning.
Solution: Ensure the tile's href links are correct, and verify the browser detection logic. Use the correct version of Chromium browser.

2. PDF Upload Errors
Problem: PDF processing fails due to mismatched versions of pdfjs-dist.
Solution: Align the API version with the worker version:

javascript
Copy
Edit
pdfjsLib.GlobalWorkerOptions.workerSrc = `https://cdnjs.cloudflare.com/ajax/libs/pdf.js/2.16.105/pdf.worker.min.js`;
3. Voice Input Issues
Problem: Speech-to-text functionality is not supported in non-Chromium browsers.
Solution: Inform users via a warning and recommend a Chromium-based browser like Google Chrome.

Future Improvements
Multilingual Support:

Enable FAQ and voice functionalities in multiple languages.
Enhanced Voice Recognition:

Improve accuracy for natural language queries.
Analytics Dashboard:

Add metrics to analyze user queries and chatbot responses.
Context-Aware Conversations:

Maintain chat context to allow more interactive and meaningful dialogues.