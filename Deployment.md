# Deployment

## 🚀 Deployment Overview

Transat 2.0 uses Expo Application Services (EAS) for building and deploying the mobile application to both iOS App Store and Google Play Store.

## 🏗️ Build Configuration

### EAS Build Setup

The project uses EAS Build for creating production-ready binaries. Configuration is defined in `eas.json`:

```json
{
  "cli": {
    "version": ">= 6.1.0"
  },
  "build": {
    "development": {
      "developmentClient": true,
      "distribution": "internal",
      "ios": {
        "resourceClass": "m-medium"
      }
    },
    "preview": {
      "distribution": "internal",
      "android": {
        "buildType": "apk"
      },
      "ios": {
        "simulator": true
      }
    },
    "production": {
      "autoIncrement": true,
      "env": {
        "NODE_ENV": "production"
      }
    }
  },
  "submit": {
    "production": {}
  }
}
```

### Build Profiles

#### Development Build
- **Purpose**: Testing with development client
- **Distribution**: Internal team only
- **Features**: Debug symbols, development tools enabled

```bash
eas build --profile development --platform all
```

#### Preview Build
- **Purpose**: Testing and QA
- **Distribution**: Internal stakeholders
- **Format**: APK for Android, Simulator build for iOS

```bash
eas build --profile preview --platform all
```

#### Production Build
- **Purpose**: App store submission
- **Distribution**: Public release
- **Features**: Optimized, minified, production-ready

```bash
eas build --profile production --platform all
```

## 📱 Platform-Specific Configuration

### iOS Configuration

#### App Store Connect Setup
1. **Bundle Identifier**: `fr.resel.transat`
2. **Team ID**: Configured in Expo account
3. **Certificates**: Managed automatically by EAS
4. **Provisioning Profiles**: Auto-generated

#### iOS Build Settings
```json
{
  "ios": {
    "icon": {
      "dark": "./assets/images/ios-icon.png",
      "light": "./assets/images/ios-icon.png", 
      "tinted": "./assets/images/ios-icon-tint.png"
    },
    "supportsTablet": true,
    "bundleIdentifier": "fr.resel.transat",
    "infoPlist": {
      "ITSAppUsesNonExemptEncryption": false,
      "NSCameraUsageDescription": "This app needs access to camera to update your profile picture.",
      "NSPhotoLibraryUsageDescription": "This app needs access to photo library to update your profile picture."
    }
  }
}
```

#### iOS Capabilities
- Push Notifications
- Background App Refresh
- Camera and Photo Library Access
- Network Extensions

### Android Configuration

#### Google Play Console Setup
1. **Package Name**: `com.yohann69.transat2_0`
2. **Signing Key**: Managed by EAS
3. **Google Services**: Firebase integration
4. **Play Console Access**: Team credentials

#### Android Build Settings
```json
{
  "android": {
    "adaptiveIcon": {
      "foregroundImage": "./assets/images/icon.png",
      "backgroundColor": "#ffffff"
    },
    "package": "com.yohann69.transat2_0",
    "googleServicesFile": "./google-services.json",
    "permissions": [
      "android.permission.RECORD_AUDIO",
      "android.permission.CAMERA",
      "android.permission.READ_EXTERNAL_STORAGE"
    ]
  }
}
```

## 🔐 Environment Management

### Environment Variables

#### Production Environment
```bash
# API Configuration
EXPO_PUBLIC_API_URL=https://api.transat.resel.fr
EXPO_PUBLIC_WS_URL=wss://api.transat.resel.fr/ws

# Authentication
EXPO_PUBLIC_JWT_SECRET=production_secret_key

# Services
EXPO_PUBLIC_SENTRY_DSN=https://sentry.io/organizations/plugimt/projects/transat-app/
EXPO_PUBLIC_ANALYTICS_ID=analytics_tracking_id

# Push Notifications
EXPO_PUBLIC_FCM_SERVER_KEY=firebase_server_key
```

#### Staging Environment
```bash
# API Configuration  
EXPO_PUBLIC_API_URL=https://staging-api.transat.resel.fr
EXPO_PUBLIC_WS_URL=wss://staging-api.transat.resel.fr/ws

# Debug Settings
EXPO_PUBLIC_DEBUG_MODE=true
EXPO_PUBLIC_LOG_LEVEL=debug
```

### Secrets Management

#### EAS Secrets
Sensitive environment variables are stored as EAS secrets:

```bash
# Set production secrets
eas secret:create --scope project --name API_SECRET --value "secret_value"
eas secret:create --scope project --name DATABASE_URL --value "postgresql://..."

# List secrets
eas secret:list --scope project
```

#### Local Development
```bash
# .env.local (not committed)
EXPO_PUBLIC_API_URL=http://localhost:8080
EXPO_PUBLIC_DEBUG_MODE=true
```

## 🔄 CI/CD Pipeline

### GitHub Actions Workflow

#### Build Workflow
```yaml
name: EAS Build
on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  build:
    name: Build and Submit
    runs-on: ubuntu-latest
    steps:
      - name: Check for EXPO_TOKEN
        run: |
          if [ -z "${{ secrets.EXPO_TOKEN }}" ]; then
            echo "You must provide an EXPO_TOKEN secret"
            exit 1
          fi

      - name: Checkout repository
        uses: actions/checkout@v3

      - name: Setup Node
        uses: actions/setup-node@v3
        with:
          node-version: 18.x
          cache: npm

      - name: Setup EAS
        uses: expo/expo-github-action@v8
        with:
          expo-version: latest
          eas-version: latest
          token: ${{ secrets.EXPO_TOKEN }}

      - name: Install dependencies
        run: npm ci --legacy-peer-deps

      - name: Build on EAS
        run: eas build --platform all --non-interactive
```

#### Release Workflow
```yaml
name: Release
on:
  release:
    types: [published]

jobs:
  build-and-submit:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      
      - name: Setup EAS
        uses: expo/expo-github-action@v8
        with:
          token: ${{ secrets.EXPO_TOKEN }}
      
      - name: Build for production
        run: eas build --platform all --profile production --non-interactive
      
      - name: Submit to stores
        run: eas submit --platform all --non-interactive
```

### Automated Testing
```yaml
name: Test
on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      
      - name: Setup Node
        uses: actions/setup-node@v3
        with:
          node-version: 18.x
          
      - name: Install dependencies
        run: npm ci --legacy-peer-deps
        
      - name: Run tests
        run: npm test
        
      - name: Type check
        run: npm run check-types
        
      - name: Lint
        run: npm run lint
```

## 📦 Release Process

### Version Management

#### Semantic Versioning
The app follows semantic versioning (semver):
- **Major** (X.0.0): Breaking changes
- **Minor** (X.Y.0): New features, backward compatible
- **Patch** (X.Y.Z): Bug fixes, backward compatible

#### Version Bumping
```bash
# Automatic version increment in app.json
{
  "expo": {
    "version": "2.1.3",
    "ios": {
      "buildNumber": "23"
    },
    "android": {
      "versionCode": 23
    }
  }
}
```

### Release Checklist

#### Pre-Release
- [ ] All tests passing
- [ ] Code review completed
- [ ] Changelog updated
- [ ] Version bumped
- [ ] Environment variables verified
- [ ] Dependencies updated
- [ ] Security scan completed

#### Release Steps
1. **Create Release Branch**
   ```bash
   git checkout -b release/v2.1.0
   git push origin release/v2.1.0
   ```

2. **Build and Test**
   ```bash
   eas build --profile production --platform all
   ```

3. **Internal Testing**
   - Deploy to internal testing group
   - Verify core functionality
   - Test on multiple devices

4. **Create GitHub Release**
   - Tag the release
   - Generate release notes
   - Attach build artifacts

5. **Submit to Stores**
   ```bash
   eas submit --platform all
   ```

#### Post-Release
- [ ] Monitor crash reports
- [ ] Check user feedback
- [ ] Update documentation
- [ ] Plan next iteration

## 🏪 App Store Submission

### iOS App Store

#### App Store Connect Configuration
1. **App Information**
   - Name: Transat 2.0
   - Bundle ID: fr.resel.transat
   - Primary Language: French
   - Category: Education

2. **App Store Optimization**
   - Keywords: campus, IMT Atlantique, student life
   - Screenshots: iPhone and iPad versions
   - App Preview: Feature demonstration videos

#### Review Guidelines Compliance
- Privacy Policy: Link to privacy policy
- Terms of Service: Clear terms and conditions
- Age Rating: 4+ (Educational content)
- Content Description: Campus utility app

### Google Play Store

#### Play Console Configuration
1. **Store Listing**
   - App Title: Transat 2.0
   - Short Description: Campus life companion
   - Full Description: Detailed feature list

2. **Content Rating**
   - Target Audience: Everyone
   - Content Guidelines: Educational app
   - Sensitive Permissions: Justified usage

#### Release Management
```bash
# Submit to internal testing
eas submit --platform android --track internal

# Promote to production
eas submit --platform android --track production
```

## 📊 Monitoring & Analytics

### Sentry Integration

#### Error Monitoring
```typescript
import * as Sentry from '@sentry/react-native';

Sentry.init({
  dsn: process.env.EXPO_PUBLIC_SENTRY_DSN,
  environment: __DEV__ ? 'development' : 'production',
  enableAutoSessionTracking: true,
  integrations: [
    new Sentry.ReactNativeTracing({
      enableUserInteractionTracing: true,
    }),
  ],
});
```

#### Performance Monitoring
- App start time tracking
- Screen navigation performance
- API response time monitoring
- Memory usage tracking

### Expo Analytics

#### Usage Tracking
```typescript
import { Analytics } from 'expo-analytics';

const analytics = new Analytics(process.env.EXPO_PUBLIC_ANALYTICS_ID);

// Track screen views
analytics.event('screen_view', {
  screen_name: 'Home',
  user_type: 'student'
});

// Track user actions
analytics.event('button_click', {
  button_name: 'book_washing_machine',
  location: 'home_widget'
});
```

### Deployment Metrics

#### Key Performance Indicators
- **Crash Rate**: < 0.1%
- **App Store Rating**: > 4.5 stars
- **Load Time**: < 3 seconds
- **API Response Time**: < 500ms
- **User Retention**: > 80% (7-day)

#### Monitoring Dashboard
- Real-time error tracking
- Performance metrics
- User engagement analytics
- App store review monitoring

## 🚨 Rollback Procedures

### Emergency Rollback

#### App Store Rollback
1. **Immediate Action**
   - Contact Apple/Google support
   - Request expedited review for hotfix

2. **Communication**
   - Notify users via push notification
   - Update app store description
   - Post on social media channels

#### EAS Build Rollback
```bash
# Revert to previous working build
eas build --profile production --platform all

# Submit previous version
eas submit --platform all
```

### Hotfix Process
1. **Create Hotfix Branch**
   ```bash
   git checkout -b hotfix/critical-fix main
   ```

2. **Minimal Fix**
   - Address only the critical issue
   - Avoid additional changes

3. **Fast-Track Testing**
   - Quick smoke tests
   - Core functionality verification

4. **Emergency Deployment**
   ```bash
   eas build --profile production --platform all --non-interactive
   eas submit --platform all --non-interactive
   ```

---

**Next Steps**: Review the [Testing & Quality](Testing-and-Quality) documentation for quality assurance processes. 