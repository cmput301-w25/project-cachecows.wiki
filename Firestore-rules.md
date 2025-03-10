//Firestore rules
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    // Username availability checks
    match /usernames/{username} {
      allow read: if true;
      allow write: if request.auth != null && request.resource.data.uid == request.auth.uid;
    }

    // User profile security
    match /users/{userId} {
      allow read, write: if request.auth != null &&
        request.auth.uid == userId;
    }

    // Mood events security
    match /mood_events/{event} {
      allow read, write: if request.auth != null;
      allow update, delete: if request.auth != null && request.auth.uid == resource.data.userId;
    }
  }
}