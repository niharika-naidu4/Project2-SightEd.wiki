Group Members
Niharika Naidu Immadi

Venkata Sai Krishna Aditya Vatturi

Nandini Vemuganti

Akhil Aitha

Sighted
Sighted is a smart, AI-powered web application that enables users to upload photos from their Google Photos account and get intelligent descriptions and quizzes based on image content. Leveraging the Google Vision API and Gemini API, the application identifies the contents of the image, generates descriptive text, creates an educational quiz, and stores the results in a personal collection. The goal is to make photo interaction not just visual, but informative and engaging.

Key Features
📸 Photo Upload, Recognition, and Description
Once the user signs in with their Google account, the app allows them to upload photos directly from Google Photos.

The Google Vision API detects objects, places, landmarks, and other elements in the image.

The Gemini API then processes the results and generates a clear and concise description of the image.

For example, if a photo of Taj Mahal is uploaded, the system identifies it correctly and generates a detailed description about its history, location, and cultural significance.

🧠 Quiz Generation and Scoring
After the description is displayed, the app presents the user with a short quiz based on the recognized image.

Questions are auto-generated using the Gemini API, based on the context of the image.

Users receive immediate feedback and their scores are shown at the end.

🗂️ Save to Personal Collection
Users can save the processed image, its generated description, and their quiz score into their personal collection, stored securely using Google Firestore.
This enables them to view and revisit their visual learning journey anytime.

Technology Stack
🔧 Frontend
React.js – Interactive and dynamic user interface

Integration with Google Sign-In for authentication

🛠️ Backend
Firebase Authentication – Secure sign-in using Google accounts

Firebase Firestore – Storing image metadata, descriptions, and user quiz history

🌐 APIs Used
Google Vision API – For object, landmark, and text detection in uploaded images

Gemini API – For generating natural language descriptions and quiz questions

(Optional for future use) OpenAI or Gemini Pro could be used for advanced NLP features

☁️ Deployment
Google App Engine (GAE) – Hosting the application on Google’s scalable PaaS platform

Includes monitoring via the GAE Dashboard to track app usage and resource metrics

Example Use Case
The user uploads a photo of the Taj Mahal from Google Photos
→ The app recognizes the monument using Google Vision API
→ A descriptive summary is generated using Gemini API
→ A quiz like "Where is Taj Mahal located?" appears
→ User submits answers, sees the score, and saves everything to their collection