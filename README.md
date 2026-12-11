
# Blood Donation App

**Course:** Mobile Application and Development (MAD) — 5th Semester Project  
**University:** Riphah International University

## Short Description

The Blood Donation App is a mobile application developed using React Native and Expo. It connects blood donors with blood seekers and helps users find potential blood donors during emergencies.

The application provides donor registration, advanced donor search, emergency blood requests, hospital and blood bank directories, donor availability management, user profiles, request history, and city lookup using the Fetch API.

## Firebase Features Used

### Firebase Authentication

- User account registration
- User login using email and password
- User logout
- User authentication and session management

### Cloud Firestore

- Store and retrieve user profiles
- Register and retrieve blood donor records
- Create and retrieve blood requests
- Update donor availability
- Update blood request status
- Manage blood request history

## GitHub Repository Link

[Blood Donation App - GitHub Repository](https://github.com/Alisha-SE/Mobile-Application-and-Development-5th-Semester-project)

## Technologies Used

- React Native & Expo (`expo`, `react-native`, `react`)
- React Navigation (`@react-navigation/native`, `@react-navigation/native-stack`)
- Firebase Authentication & Cloud Firestore (`firebase`)
- AsyncStorage (`@react-native-async-storage/async-storage`)

## Application Screens

- **Authentication:** `LoginScreen`, `SignupScreen`, `SetupRequiredScreen`
- **Dashboard & Profile:** `HomeScreen`, `ProfileScreen`, `AvailabilityScreen`
- **Donor & Seeker Workflows:** `DonorScreen`, `SeekerScreen`, `DonorDetailScreen`
- **Blood Requests:** `RequestScreen`, `MyRequestsScreen`
- **Directories & Support:** `HospitalScreen`, `BloodBankScreen`, `CityLookupScreen`, `FAQScreen`, `SocialScreen`

## How to Run Locally

1. **Clone the repository:**
   ```bash
   git clone https://github.com/Alisha-SE/Mobile-Application-and-Development-5th-Semester-project.git
   cd Mobile-Application-and-Development-5th-Semester-project
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```

3. **Configure Firebase environment variables:**
   - Copy `.env.example` to `.env`
   - Replace the placeholder values in `.env` with your Firebase Web App credentials from Firebase Console.

4. **Start the app:**
   ```bash
   npx expo start
   ```

5. **Run unit tests:**
   ```bash
   npm test
   ```
