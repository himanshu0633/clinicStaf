# Clinic Staff App (React Native CLI)

Premium React Native CLI source structure for the clinic staff side, based only on the provided project docs:
- Visit Management Flow + APIs (MongoDB)
- Postman Collection variables and endpoints
- Clinic App Frontend Screen Flow v1.0

## Included Roles
- Doctor
- Reception / OPD
- Lab Staff
- Medical Store
- Clinic Admin

## Included Features
- React Native CLI app structure
- Premium light/dark theme
- Centralized safe area handling
- Role-based login shell
- Dashboard / Queue / Actions / Settings tabs
- API client with bearer token support
- AsyncStorage session persistence

## Login API
Current login uses:
- `POST /api/clinic-admin/login`

Because your shared backend docs clearly provide clinic account login from this route. Role selection is used to switch UI access inside the app shell.

## Base URL
Update here:
- `src/api/client.js`

Current value:
- `http://localhost:5000/api`

## Install
```bash
npm install
```

## Run Android
```bash
npm run android
```

## Run iOS
```bash
cd ios && pod install && cd ..
npm run ios
```

## Notes
This is a clean premium CLI handoff project structure for dev implementation. It is aligned to your provided flow and screen mapping:
- Reception / OPD => patient register, visit book, queue, OPD payment, vitals
- Doctor => consultation, tests, medicines, follow-up, case status
- Lab => test queue and report upload
- Medical Store => billing and payment status updates
- Clinic Admin => sub admin / staff accounts and settings

## Suggested Next Step
Wire the remaining live endpoints screen-by-screen on top of this structure.
# clinic
