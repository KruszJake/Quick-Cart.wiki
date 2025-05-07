# Quick Cart

## Purpose
Provide a fast, cross-platform way for users to plan meals and generate smart grocery lists. The app streamlines the entire shopping workflow—**idea → meal plan → organized list**—while showcasing how Google Gemini can be embedded in a production Flutter application backed by Firebase.

## Brief Description
Quick Cart lets shoppers create, edit, and reuse grocery lists, attach recipes or AI-generated meals, and sync everything in real time across devices. Users can enter meals manually or let the Gemini API suggest dishes (with full ingredient breakdowns) that drop straight into their lists.

## Main Features
- **Smart meal generation** – One-tap Gemini prompt returns recipe ideas with ingredient lists  
- **Grocery list builder** – Add, remove, reorder items
- **Meal library** – Save favorite meals and re-add them to future lists  
- **Real-time sync** – Lists and meals persist in Firestore and update instantly across devices  
- **Account management** – Email/social sign-in via Firebase Auth with per-user data isolation  
- **Offline caching** – View/edit lists without connectivity; changes sync when online  
- **Cloud Functions automations** – Background tasks (e.g., analytics logging, reminder push-notifications)  
- **Analytics & crash reporting** – Firebase Analytics for usage and stability insights  

## Technologies Used
- **Flutter / Dart** – Cross-platform UI and business logic  
- **FlutterFlow** – Rapid UI scaffolding and component generation  
- **Firebase Suite**  
  - Firebase Authentication  
  - Firestore Database  
  - Cloud Functions  
  - Storage  
  - Analytics, Test Lab  
- **Google Gemini API** – Generative AI for meal suggestions  

