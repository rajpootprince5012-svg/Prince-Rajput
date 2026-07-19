# Firebase Setup Guide for AI Dubber Android App

## 📱 Firebase Integration Steps

### 1. Get google-services.json
```bash
# Go to Firebase Console
# https://console.firebase.google.com/

# Steps:
1. Create new project or select existing
2. Add Android app
3. Enter Package Name: com.rajpoot.aidubber
4. Download google-services.json
5. Place in app/ directory
```

### 2. Add Firebase Dependencies

**In app/build.gradle.kts:**
```gradle
plugins {
    id("com.google.gms.google-services")
    id("com.google.dagger.hilt.android")
}

dependencies {
    implementation(platform("com.google.firebase:firebase-bom:32.7.0"))
    implementation("com.google.firebase:firebase-auth-ktx")
    implementation("com.google.firebase:firebase-firestore-ktx")
    implementation("com.google.firebase:firebase-storage-ktx")
    implementation("com.google.firebase:firebase-analytics-ktx")
    implementation("com.google.firebase:firebase-messaging-ktx")
    
    // Hilt
    implementation("com.google.dagger:hilt-android:2.48")
    kapt("com.google.dagger:hilt-compiler:2.48")
    
    // Coroutines
    implementation("org.jetbrains.kotlinx:kotlinx-coroutines-android:1.7.3")
}
```

### 3. Enable Firebase Services

**Authentication:**
- Go to Authentication
- Enable Email/Password method
- Optional: Enable Google Sign-In

**Firestore Database:**
- Create new database
- Start in test mode
- Select region

**Cloud Storage:**
- Get started
- Create storage bucket

### 4. Firestore Rules (Development)
```firestore
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /users/{userId} {
      allow read, write: if request.auth.uid == userId;
      
      match /projects/{projectId} {
        allow read, write: if request.auth.uid == userId;
        
        match /subtitles/{subtitleId} {
          allow read, write: if request.auth.uid == userId;
        }
      }
    }
  }
}
```

### 5. Storage Rules (Development)
```
rules_version = '2';
service firebase.storage {
  match /b/{bucket}/o {
    match /users/{userId}/{allPaths=**} {
      allow read, write: if request.auth.uid == userId;
    }
  }
}
```

## 📚 Usage Examples

### Sign Up User
```kotlin
@HiltViewModel
class AuthViewModel @Inject constructor(
    private val firebaseAuth: FirebaseAuthService
) : ViewModel() {
    
    fun signUp(email: String, password: String) {
        viewModelScope.launch {
            val success = firebaseAuth.signUpWithEmail(email, password)
            if (success) {
                // Navigate to home
            }
        }
    }
}
```

### Save Project
```kotlin
suspend fun saveProject(userId: String, projectData: Map<String, Any>) {
    val projectId = UUID.randomUUID().toString()
    firestore.saveProject(userId, projectId, projectData)
}
```

### Upload Video
```kotlin
suspend fun uploadVideo(userId: String, projectId: String, videoBytes: ByteArray) {
    val url = storage.uploadVideo(userId, projectId, videoBytes)
    // Save URL to Firestore
}
```

### Get Projects
```kotlin
viewModelScope.launch {
    val projects = firestore.getProjects(currentUserId)
    updateUI(projects)
}
```

## 🔐 Security Best Practices

1. ✅ Use Firestore Rules to validate access
2. ✅ Store API keys in BuildConfig
3. ✅ Use proper authentication flows
4. ✅ Enable Cloud Armor for DDoS protection
5. ✅ Set up backup and recovery

## 🐛 Common Issues & Solutions

| Issue | Solution |
|-------|----------|
| google-services.json not found | Place in `app/` directory |
| SHA-1 mismatch | Run `./gradlew signingReport` |
| Permission denied | Check Firestore/Storage rules |
| Auth not working | Verify auth method enabled in Firebase |
| File upload fails | Check storage permissions and quota |

## 🚀 Deployment Checklist

- [ ] Replace test mode rules with production rules
- [ ] Set up Firebase authentication providers
- [ ] Configure storage security rules
- [ ] Enable backups
- [ ] Set up monitoring & alerts
- [ ] Test all Firebase features
- [ ] Review security rules before production
