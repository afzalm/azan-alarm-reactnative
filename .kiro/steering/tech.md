# Technical Stack

## Framework & Runtime

- **React Native**: 0.83.1 (CLI-based, not Expo)
- **TypeScript**: 5.8.3
- **Node.js**: >=20
- **React**: 19.2.0

## Core Libraries

### State Management
- **TanStack Query** (React Query): Server state, caching, and data fetching
- **Zustand**: Local UI state (if needed)

### Navigation
- **React Navigation**: Native stack + bottom tabs
- **react-native-safe-area-context**: Safe area handling
- **react-native-screens**: Native screen optimization

### Storage & Data
- **react-native-mmkv**: Fast key-value storage (primary)
- **AsyncStorage**: Fallback storage
- **adhan**: Prayer times calculation library

### UI & Styling
- **react-native-reanimated**: Animations
- **react-native-gesture-handler**: Touch gestures
- **react-native-vector-icons**: Icon library
- **dayjs**: Date/time manipulation

### Native Features
- **react-native-permissions**: Permission handling
- **@react-native-community/geolocation**: GPS location
- **@react-native-community/netinfo**: Network status
- **react-native-notifications**: Push notifications
- **react-native-background-actions**: Background tasks
- **react-native-background-timer**: Background timers

### Firebase Integration
- **@react-native-firebase/app**: Core Firebase
- **@react-native-firebase/auth**: Authentication
- **@react-native-firebase/firestore**: Cloud database
- **@react-native-firebase/analytics**: Analytics
- **@react-native-firebase/storage**: File storage

### Development Tools
- **ESLint**: Code linting with @react-native config
- **Prettier**: Code formatting (single quotes, trailing commas)
- **Jest**: Testing framework
- **TypeScript ESLint**: TypeScript-specific linting

## Common Commands

### Development
```bash
# Start Metro bundler
npm start

# Run on Android
npm run android

# Run on iOS (requires CocoaPods setup)
bundle install              # First time only
bundle exec pod install     # After native dependency changes
npm run ios

# Lint code
npm run lint

# Run tests
npm test
```

### iOS Setup
```bash
# Install Ruby dependencies (first time)
bundle install

# Install CocoaPods dependencies (after native changes)
cd ios && bundle exec pod install && cd ..
```

### Build
```bash
# EAS Build (Expo Application Services)
# Pre-install script runs: bash ./scripts/eas-build-pre-install.sh
```

## Project Configuration

### TypeScript
- Extends `@react-native/typescript-config`
- Jest types included
- Excludes: node_modules, Pods

### ESLint
- Extends `@react-native` config
- Root configuration

### Prettier
- Arrow parens: avoid
- Single quotes: true
- Trailing commas: all

## Architecture Patterns

### Service Layer
All business logic is encapsulated in services under `src/services/`:
- `PrayerTimesService`: Prayer time calculations and caching
- `LocationService`: GPS and location management
- `AlarmService`: Alarm scheduling and management
- `NotificationService`: Push notification handling
- `StorageService`: MMKV wrapper for key-value storage
- `SettingsService`: App settings management

### Custom Hooks
React hooks for component logic under `src/hooks/`:
- `usePrayerTimes`: Prayer times data and countdown
- `useLocation`: Location state and updates
- `useAlarms`: Alarm management
- `useTheme`: Theme context access

### Feature-Based Structure
Screens organized by feature under `src/features/`:
- `home/`: Main dashboard
- `alarms/`: Alarm management
- `location/`: Location selection
- `qibla/`: Qibla compass
- `settings/`: App settings

### Type Safety
All types defined in `src/types/index.ts`:
- `Prayer`: Union type for prayer names
- `Location`: Location data structure
- `PrayerTime`: Prayer time with metadata
- `Alarm`: Alarm configuration
- `AppSettings`: User preferences
- Enums for calculation methods, juristic methods, themes
