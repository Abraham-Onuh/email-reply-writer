# AI Email Reply Generator with a Chrome Extension Feature


## Overview
A full-stack application that generates AI-powered email replies using Spring Boot, Google's Gemini API, React, and a Chrome extension for Gmail integration.


## Features
- **Backend**: Spring Boot REST API using Google's Gemini API to generate context-aware email replies based on specified tones (e.g., professional, casual, etc.).
- **Frontend**: A web interface allowing users to input email content, select a tone, and generate AI-driven replies with a copy-to-clipboard feature.
- **Chrome Extension**: Integrates with Gmail's UI, injecting an "AI Reply" button that fetches email content, communicates with the backend, and inserts AI-generated replies into the email compose box.
- **AI Integration**: Utilizes Google's Gemini API (free tier) to generate intelligent, context-aware email responses.


## Tech Stack
- **Backend**: Spring Boot, Java 17, Maven, Spring Web, Lombok
- **Frontend**: React
- **AI**: Google's Gemini API
- **Extension**: JavaScript, Chrome Extension APIs
- **Tools**: IntelliJ IDEA, Postman (for API testing)


## Setup
1. **Backend**: Use Spring Initializer (Maven, Java 17, Spring Web, Lombok). Configure Gemini API key in `application.properties`. Run the app.
2. **Frontend**: Create a React project with which you connect to the backend API.
3. **Chrome Extension**: Define `manifest.json` and JavaScript for Gmail integration. Load in Chrome Developer Mode.
4. **Gemini API**: Get API key from [ai.google.dev](https://ai.google.dev).


## Usage
- **Web Application**: Access the React frontend through the URL obtained from running "npm run dev" in your IDE. Then while on the web interface paste an email, select a tone (e.g., professional), and generate an AI reply. Copy the response to use elsewhere.
- **Gmail Integration**: In Gmail, click "Reply" on an email. The Chrome extension adds an "AI Reply" button. Click it to generate and insert an AI-crafted reply directly into the compose box.


## Tutorial
This project is based on the YouTube tutorial by EmbarkX [EmbarkX YouTube Tutorial](https://www.youtube.com/watch?v=hpiO9CKkKfU&t=5213s&ab_channel=EmbarkX%7CLearnProgramming).
Website: https://embarkx.com/


## License
MIT License