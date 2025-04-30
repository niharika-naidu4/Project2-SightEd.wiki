# Google Analytics 4 (GA4) Integration

The SightEd application integrates Google Analytics 4 for both frontend and backend monitoring. This ensures real-time insights into user activity, event logging, and behavior tracking across the platform.

---

## Realtime User Activity (Frontend)

The following screenshot demonstrates that GA4 is successfully tracking page views and user activity on the frontend:

### Realtime Report – Pages
<img width="1468" alt="Screenshot 2025-04-30 at 2 50 00 PM" src="https://github.com/user-attachments/assets/8a9027af-7b73-484a-8439-09b26eb681e0" />


- **Active Users:** 2  
- **Pages Tracked:**  
  - `/analytics-test.html`  
  - `/sign-in`  
- **Source:** [analytics.google.com](https://analytics.google.com)

This confirms that Google Analytics 4 is actively logging page views on all routed React pages. The implementation uses Google Tag Manager to load GA4 via a global configuration tag and custom triggers.

---

## Tracking Setup Summary

- **Frontend:**  
  - Google Tag Manager used to load GA4 Configuration tag on all pages.  
  - Custom GA4 Event Tags (e.g., `upload_started`) are triggered via form submission.
- **Backend:**  
  - Server events (`upload_started`, `vision_api_called`, `analysis_saved_to_firestore`) are sent using the Measurement Protocol API.  
  - Environment-based credentials are securely loaded from `.env`.

---

##Why This Matters

- Tracks page engagement across users and sessions.
- Validates event triggers from both frontend interactions and backend processes.
- Supports complete analysis for user flow and performance optimization.

---

## Event Verification

To view custom events, go to:
> **Reports > Realtime > Events**

Example expected events:
- `upload_started`
- `vision_api_called`
- `fetch_saved_analyses`

---

## Google Integration Overview

SightEd incorporates multiple Google services for a seamless, data-driven experience:

- **Google Analytics 4** is implemented via both frontend (GTM) and backend (Measurement Protocol) to provide end-to-end user tracking.
- **Google Cloud Vision API** is used to analyze uploaded images, extract labels and landmarks, and generate educational insights.
- **Google Gemini API** is used to generate AI-powered descriptions, scientific facts, and quiz questions based on image content.
- **Google Photos API** integration allows users to upload images directly from their Google account.

All results from these services are processed, logged, and displayed within the app. The backend ensures events are logged to Google Analytics, while users receive AI-enriched content, all powered by Google's ecosystem of APIs.

---

## Google Incorporated into the Project – Summary

The SightEd project incorporates several key Google technologies, and results are clearly demonstrated:

- **Google Analytics 4 (GA4)** is fully integrated:
  - **Frontend:** Using Google Tag Manager and custom GA4 Event Tags
  - **Backend:** Using Measurement Protocol and secure event logging
- **Google Cloud Vision API** processes image uploads and returns detailed labels and landmarks.
- **Google Gemini API** enriches the content by generating structured educational outputs like scene descriptions, scientific facts, and quizzes.
- **Google Photos API** enables users to upload images directly from their Google account.

### 🔍 Results Provided:
- Realtime event tracking is visible in GA4 dashboards
- Vision API results are parsed and saved to Firestore
- User-generated insights are returned instantly and displayed in the app

This confirms that both the functionality and the analytics tracking across Google services are operational and successfully demonstrated in the application.
