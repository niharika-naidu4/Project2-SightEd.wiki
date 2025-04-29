
# Sighted

## Group Members
- Niharika Naidu Immadi  
- Venkata Sai Krishna Aditya Vatturi  
- Nandini Vemuganti  
- Akhil Aitha  

---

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

- Frontend: React.js  
- Backend: Firebase Authentication + Firestore  
- Cloud Platform: Google App Engine (GAE)  
- APIs Used: Google Vision API, Gemini API  

---

# Development History

## GitHub Repository Commits

**Screenshot of Commits:**  
*(Attach a screenshot showing your GitHub commit history here)*

## GitHub Issues and Progress Tracking

**Screenshots of Issues Board Over Time:**  

![Screenshot 2025-04-29 020151](https://github.com/user-attachments/assets/660874dd-c4f5-4ee3-b028-3ea12733fd57)


## Major Code Files

| Filename | Description |
|:---------|:------------|
| `App.jsx` | Main app routing between pages (Login, Upload, Collection, Quiz). |
| `firebase.js` | Initializes Firebase app with Authentication and Firestore setup. |
| `VisionService.js` | Handles calls to the Google Vision API for image analysis. |
| `GeminiService.js` | Handles calls to the Gemini API for generating descriptions and quizzes. |
| `LoginPage.jsx` | Login screen allowing Google OAuth login. |
| `UploadPage.jsx` | Upload and preview selected images from Google Photos. |
| `QuizComponent.jsx` | Displays AI-generated quiz, handles scoring logic. |
| `CollectionPage.jsx` | Displays user's saved images, descriptions, and scores from Firestore. |
| `ResultPage.jsx` | Shows final quiz results and provides save options. |
| `index.js` | Entry point for rendering the React app. |
| `package.json` | Lists dependencies like React, Firebase, Axios, etc. |
| `firebase.json` | Configures Firebase deployment rules (optional). |

---

# Demonstration of Application Working

### 1. User signs in with Google  
![Sign In](https://github.com/user-attachments/assets/5efeb6f2-3476-43ef-b2f7-9838ef29ffe3)

### 2. User selects an image from Google Photos  
![Select Image 1](https://github.com/user-attachments/assets/8071bf0b-d8f1-4bad-9481-9ddfb57f5e11)
![Select Image 2](https://github.com/user-attachments/assets/c87913b8-5299-4583-aa13-4fb91236c4b2)

### 3. Image analyzed using Google Vision API  
![Vision API Result](https://github.com/user-attachments/assets/6e29cb5b-3be9-480c-840c-60589e54ab93)

### 4. Gemini API generates description and quiz  
![Gemini API Description](https://github.com/user-attachments/assets/2b65a3e9-b190-4b7f-9d52-7125698cf7d6)
![Gemini API Quiz](https://github.com/user-attachments/assets/2b0d2cd2-7cd4-4d7a-903b-856071f4a324)

### 5. User attempts the quiz and receives a score  
![Quiz Score](https://github.com/user-attachments/assets/dfbdaedf-7d08-4e42-a7a4-9b7d3aebe90c)

### 6. All data saved to Firestore  
![Firestore Data Saved](https://github.com/user-attachments/assets/d49cbe62-d6ad-4a82-83eb-3aebab2d46b2)

---

# Demonstration for Each Team Member

- Niharika Naidu Immadi: Uploaded photo, completed quiz
- Venkata Sai Krishna Aditya Vatturi: Uploaded landmark, completed quiz
- Nandini Vemuganti: Uploaded historical site, verified database
- Akhil Aitha: Uploaded image, generated description

---

# Google Database Usage

## Firestore Database Setup

- Firestore used with document model:
  - Collection: `user_uploads`
  - Fields per document: `imageURL`, `description`, `quizQuestions`, `userScore`

## How Data is Added/Updated/Removed

- **Add:** New document created after each image upload and processing.
- **Update:** Document updates after user retakes quiz.
- **Delete:** User can manually delete saved images.

## Sample Query
```javascript
db.collection("user_uploads").where("userId", "==", currentUser.uid).get();
db.collection("user_uploads").doc(documentId).delete();
```

---

# Challenges & Future Work

### What Didn’t Work
- Delay in API responses during high loads
- Google Photos API permission configuration issues

### Future Enhancements
- Voice-based search and upload
- Advanced filtering and sorting of images
- More diverse quiz formats

### What We Learned
- Integrating cloud services into full-stack web apps
- Real-time data handling with Firestore
- App deployment and scaling on Google App Engine
- Using GitHub for project management

