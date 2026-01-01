# Project Structure

## Root Files

- `App.tsx`: Root component with QueryClient and ThemeProvider setup
- `index.js`: React Native entry point
- `package.json`: Dependencies and scripts
- `tsconfig.json`: TypeScript configuration
- `jest.config.js` / `jest.setup.js`: Test configuration
- `babel.config.js`: Babel configuration
- `metro.config.js`: Metro bundler configuration
- `.eslintrc.js` / `.prettierrc.js`: Code quality tools
- `app.json`: React Native app configuration
- `eas.json`: Expo Application Services configuration
- `prd.md`: Product requirements document

## Source Directory (`src/`)

### `src/assets/`
Static assets like sounds and images
- `sounds/`: Adhan audio files (Madina, Makkah, Mishari, Takbir)
  - `index.ts`: Sound exports

### `src/components/`
Reusable UI components
- `AlarmCard.tsx`: Alarm list item
- `CountdownTimer.tsx`: Next prayer countdown display
- `HijriDate.tsx`: Islamic calendar date
- `LocationCard.tsx`: Location display card
- `PrayerTimeCard.tsx`: Prayer time list item
- `RepeatDaysSelector.tsx`: Day selection for alarms

### `src/constants/`
App-wide constants
- `alarms.ts`: Alarm-related constants
- `storage.ts`: Storage keys and cache durations
- `theme.ts`: Color scheme and typography (Material Design 3)

### `src/contexts/`
React contexts
- `ThemeContext.tsx`: Theme provider (light/dark/system)

### `src/features/`
Feature-based screen modules
- `alarms/AlarmsScreen.tsx`: Alarm management screen
- `home/HomeScreen.tsx`: Main dashboard with prayer times
- `location/LocationScreen.tsx`: Location selection screen
- `qibla/QiblaScreen.tsx`: Qibla compass screen
- `settings/SettingsScreen.tsx`: App settings screen

### `src/hooks/`
Custom React hooks
- `useAlarms.ts`: Alarm state management
- `useLocation.ts`: Location state management
- `usePrayerTimes.ts`: Prayer times data with React Query
- `useTheme.ts`: Theme context hook

### `src/navigation/`
Navigation configuration
- `AppNavigator.tsx`: Bottom tab navigator setup with 5 tabs (Home, Alarms, Qibla, Location, Settings)

### `src/services/`
Business logic layer (service pattern)
- `AlarmService.ts`: Alarm scheduling and management
- `LocationService.ts`: GPS and location handling
- `NotificationService.ts`: Push notification management
- `PrayerTimesService.ts`: Prayer time calculations using adhan library
- `QiblaService.ts`: Qibla direction calculation
- `SettingsService.ts`: User preferences management
- `StorageService.ts`: MMKV storage wrapper

### `src/types/`
TypeScript type definitions
- `index.ts`: All shared types, interfaces, and enums

### `src/utils/`
Utility functions
- `ErrorHandler.ts`: Error handling utilities
- `PermissionUtils.ts`: Permission request helpers
- `alarmUtils.ts`: Alarm-related utilities
- `dateUtils.ts`: Date formatting and manipulation
- `prayerUtils.ts`: Prayer name formatting and next prayer logic

## Platform Directories

### `android/`
Android native code and configuration
- `app/`: Android app module
  - `src/main/java/com/azanalarm/`: Kotlin source files
  - `src/main/res/`: Android resources (icons, strings, styles)
  - `build.gradle`: App-level Gradle config
- `build.gradle`: Project-level Gradle config
- `gradle.properties`: Gradle properties
- `settings.gradle`: Gradle settings

### `ios/`
iOS native code and configuration
- `AzanAlarm/`: iOS app target
  - `AppDelegate.swift`: App delegate
  - `Info.plist`: iOS app configuration
  - `Images.xcassets/`: App icons and images
  - `LaunchScreen.storyboard`: Launch screen
  - `PrivacyInfo.xcprivacy`: Privacy manifest
- `AzanAlarm.xcodeproj/`: Xcode project
- `Podfile`: CocoaPods dependencies

## Test Directory (`__tests__/`)

- `App.test.tsx`: App component tests
- `services/`: Service layer tests
  - `QiblaService.test.ts`
- `utils/`: Utility function tests
  - `alarmUtils.test.ts`
  - `dateUtils.test.ts`
  - `prayerUtils.test.ts`

## Scripts Directory (`scripts/`)

- `eas-build-pre-install.sh`: Pre-build script for EAS

## Conventions

### File Naming
- Components: PascalCase (e.g., `PrayerTimeCard.tsx`)
- Services: PascalCase with Service suffix (e.g., `PrayerTimesService.ts`)
- Hooks: camelCase with use prefix (e.g., `usePrayerTimes.ts`)
- Utils: camelCase (e.g., `dateUtils.ts`)
- Constants: camelCase (e.g., `theme.ts`)
- Types: camelCase for file, PascalCase for exports (e.g., `index.ts` exports `Prayer`, `Location`)

### Import Order
1. React and React Native imports
2. Third-party libraries
3. Local components
4. Services and hooks
5. Utils and constants
6. Types

### Component Structure
- Functional components with TypeScript
- Props interface defined above component
- Hooks at top of component
- Event handlers below hooks
- Render logic at bottom
- StyleSheet at end of file

### Service Pattern
- Services are singleton classes with static methods or exported instances
- Interface defined first, implementation class second
- Export instance at bottom (e.g., `export const prayerTimesService = new PrayerTimesServiceImpl()`)

### State Management
- Server state: TanStack Query (prayer times, location data)
- Local UI state: React useState/useReducer
- Global state: React Context (theme)
- Persistent state: MMKV via StorageService
