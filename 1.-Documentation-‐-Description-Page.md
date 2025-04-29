## Overview

**Sighted** is an intelligent photo analysis web application developed for the **Web Systems** course.  
It allows users to log in via Google, upload images from their Google Photos, receive AI-generated descriptions, take a quiz about the image, and save results to a personal collection.

**Application Name**: Sighted  
**Deployed URL**: https://sighted-82cad.web.app

The application uses the **Google Vision API** to detect objects and landmarks, and the **Gemini API** to generate detailed descriptions and quizzes.

---

## Key Features

### Image Upload and Recognition
- Users log in with their Google account and select images from Google Photos.
- Images are analyzed using the **Google Vision API** to detect landmarks, objects, and labels.
- Identified labels are processed by the **Gemini API** to create natural-language descriptions.

### AI-Generated Description
- Rich contextual descriptions generated for the detected objects.
- Example: Uploading an image of the *Taj Mahal* provides historical and cultural information.

### Auto-Generated Quiz
- Dynamic quizzes are generated about the recognized object.
- Sample questions include:
  - "Where is the Taj Mahal located?"
  - "Who built the Taj Mahal?"
- Users immediately receive scores.

### Save to Personal Collection
- Each processed image, description, and quiz result is stored securely in the user's Firestore collection.

---

## Technology Stack

### Backend
- Node.js
- Express.js
- Firebase Firestore (database)
- Google Cloud Vision API
- Google Gemini API

### Frontend
- React
- TypeScript
- Material-UI
- React Router
- Clerk for authentication
- Google OAuth for Google Photos integration
- Google Photos API integration

---
