# MedRemind: Medicine Reminder App with OCR Verification

A cross-platform React Native app built with Expo that helps users schedule medicine reminders, verify medicines using OCR, and track missed doses.

## Features

- **Medicine Scheduling**: Create schedules with daily/weekday times or interval-based (every N hours) reminders
- **Local Notifications**: Receive in-app notifications for scheduled medicine doses (10-minute reminders)
- **OCR Verification**: Capture medicine photos and verify against your schedule using the Ollama Cloud API
- **Missed Dose Tracking**: Automatically track missed doses
- **Local Storage**: All data is securely stored locally using AsyncStorage (No external database required)
- **Secure Login**: Includes a login screen for user access (currently uses hardcoded credentials for demonstration)

## Prerequisites

- Node.js (v18 or later)
- npm or yarn
- Expo CLI (`npm install -g expo-cli`)
- EAS CLI (`npm install -g eas-cli`)
- Ollama API key for OCR functionality (Ollama Cloud API)

## Setup Instructions

### 1. Install Dependencies

```bash
npm install
```

### 2. Configure Environment Variables

Set your Ollama Cloud API key and endpoint as an environment variable:

Create a `.env` file in the project root:
```bash
EXPO_PUBLIC_OLLAMA_API_KEY=your_ollama_api_key
EXPO_PUBLIC_OLLAMA_API_URL=https://api.ollama.com/v1/chat/completions
```

### 3. Run the App

```bash
npm start
```d

Then:
- Press `a` for Android
- Press `i` for iOS (requires macOS)
- Scan QR code with Expo Go app on your device

**Login Credentials**:
- Username: `user`
- Password: `password`

## Project Structure

```text
app/
├── src/
│   ├── constants/
│   │   └── user.ts               # Guest user ID constant
│   ├── navigation/
│   │   └── RootNavigator.tsx     # Navigation setup
│   ├── screens/
│   │   ├── LoginScreen.tsx       # Hardcoded Login screen
│   │   ├── HomeScreen.tsx        # Dashboard
│   │   ├── MedicationScreen.tsx  # Medicine schedule management
│   │   ├── OCRScreen.tsx         # Legacy/Alternative OCR view
│   │   └── VerifyMedsScreen.tsx  # Verify meds using Camera and Ollama OCR
│   └── services/
│       ├── medicines.ts          # Medicine CRUD operations (AsyncStorage)
│       ├── scheduler.ts          # Notification scheduling
│       ├── doseEvents.ts         # Dose event logging (AsyncStorage)
│       └── ocr.ts                # OCR with Ollama Cloud API
├── App.tsx                       # Root component
└── package.json
```

## Usage

### Creating a Medicine Schedule

1. Login using `user` / `password`.
2. From the **Dashboard**, tap **Manage Meds**.
3. Enter the medicine name and select the schedule type.
4. Save the medication.

### OCR Verification

1. From the **Dashboard**, tap **Verify Meds**.
2. Tap **Take Photo** or choose an image from your gallery.
3. The app will securely send the image to the Ollama Cloud API to extract text.
4. If the extracted text matches your scheduled medication, it's verified.

### Viewing Today's Schedule

1. The Dashboard shows all the scheduled doses for the current day.
2. Status will show as "TAKEN", "MISSED", or "PENDING".

## Notification Behavior

- Notifications are scheduled for active medicines
- Missed doses are automatically logged when checking the schedule (e.g. on app startup or periodically)
- Notifications require permission on first launch

## Troubleshooting

### Notifications not working
- Ensure notification permissions are granted
- Check device notification settings
- For iOS: Notifications may require a physical device

### OCR not working
- Verify the `EXPO_PUBLIC_OLLAMA_API_KEY` and URL are set correctly in `.env`
- Ensure you have a stable network connection
- Ensure the image is clear and the medicine name is readable

## Building for Production

Use EAS Build:
```bash
npm install -g eas-cli
eas build --platform android
eas build --platform ios
```

## License

MIT
