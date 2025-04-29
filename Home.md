# Sighted

## Group Members
- Niharika Naidu Immadi  
- Venkata Sai Krishna Aditya Vatturi  
- Nandini Vemuganti  
- Akhil Aitha  

---

## Overview

**Sighted** is an intelligent photo analysis web application developed for the **Web Systems** course. It enables users to sign in via Google, upload images from their Google Photos, and receive detailed AI-generated descriptions and quizzes. The application uses the **Google Vision API** to detect objects and landmarks in images, and the **Gemini API** to generate contextual descriptions and quiz questions. Results, including quiz scores, are saved to a personal collection in **Firestore**.

---

## Key Features

### Image Upload and Recognition
- Users log in using their Google account and select an image from their Google Photos.
- The **Google Vision API** analyzes the uploaded image, detecting objects, landmarks, and labels.
- Identified labels are sent to the **Gemini API** to produce meaningful descriptions.

### AI-Generated Description
- Based on the content detected, **Gemini API** generates a rich and relevant description.
- For example, uploading a photo of the *Taj Mahal* results in a detailed explanation about its architecture and history.

### Auto-Generated Quiz
- A quiz is created based on the image’s content using **Gemini API**.
- Sample questions include:
  - “Where is the Taj Mahal located?”
  - “Who built the Taj Mahal?”
- Users receive their score after completing the quiz.

### Save to Personal Collection
- The image, its description, and the quiz score are stored in the user’s personal collection using **Google Firestore**.
- Users can revisit previously analyzed photos and their results.

---

## Technology Stack

- **Frontend**: React.js  
- **Backend**: Firebase (Authentication + Firestore)  
- **Cloud Platform**: Google App Engine (GAE)  
- **APIs Used**: Google Vision API, Gemini API  

---

## Example Flow

### 1. User signs in with Google 
 
<img width="1470" alt="Screenshot 2025-04-28 at 11 16 47 PM" src="https://github.com/user-attachments/assets/5efeb6f2-3476-43ef-b2f7-9838ef29ffe3" />

### 2. User selects an image from Google Photos  

<img width="1467" alt="Screenshot 2025-04-28 at 11 13 37 PM" src="https://github.com/user-attachments/assets/8071bf0b-d8f1-4bad-9481-9ddfb57f5e11" />
<img width="1469" alt="Screenshot 2025-04-28 at 11 13 16 PM" src="https://github.com/user-attachments/assets/c87913b8-5299-4583-aa13-4fb91236c4b2" />

### 3. Image is analyzed using Google Vision API  

<img width="1469" alt="Screenshot 2025-04-28 at 11 14 03 PM" src="https://github.com/user-attachments/assets/6e29cb5b-3be9-480c-840c-60589e54ab93" />

### 4. Gemini API generates a description and a quiz 

<img width="1469" alt="Screenshot 2025-04-28 at 11 14 41 PM" src="https://github.com/user-attachments/assets/2b65a3e9-b190-4b7f-9d52-7125698cf7d6" />
<img width="1470" alt="Screenshot 2025-04-28 at 11 14 53 PM" src="https://github.com/user-attachments/assets/2b0d2cd2-7cd4-4d7a-903b-856071f4a324" />
 
### 5. User attempts the quiz and receives a score  

<img width="1470" alt="Screenshot 2025-04-28 at 11 15 14 PM" src="https://github.com/user-attachments/assets/dfbdaedf-7d08-4e42-a7a4-9b7d3aebe90c" />

### 6. All data is saved to Firestore

![WhatsApp Image 2025-04-29 at 01 18 10_1aff3bfc](https://github.com/user-attachments/assets/d49cbe62-d6ad-4a82-83eb-3aebab2d46b2)

---

## Deployment & Monitoring

- The application is deployed using **Google App Engine (GAE)**.
- Usage metrics and logs are tracked via the **GAE Dashboard** for performance monitoring and resource tracking.

---

## Database Usage (Google Firestore)

The application stores the following data for each user:
- Metadata from uploaded images  
- Generated descriptions  
- Quiz questions and results  

Data is written to Firestore after every image upload and quiz interaction. Users can retrieve this data anytime from their collection.

---

## Challenges & Future Work

### What Didn’t Work
- Occasionally experienced slow API response times under high traffic
- Initial issues with Google Photos API integration and permission scopes

### Future Enhancements
- Enable voice-based photo querying using speech-to-text  
- Add category-based filtering for stored images  
- Support more quiz types like multiple-choice and true/false questions

### What We Learned
- How to integrate multiple cloud-based APIs into a full-stack app  
- Managing authentication and real-time storage with Firebase  
- Deploying and monitoring apps on Google Cloud Platform  
- Collaborating effectively using GitHub and issue tracking