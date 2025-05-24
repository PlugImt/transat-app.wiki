# Internationalization (i18n)

## 🌍 Overview

Transat 2.0 supports multiple languages to accommodate the diverse international student body at IMT Atlantique. The app uses i18next with React Native for comprehensive internationalization support.

## 🗣️ Supported Languages

The app currently supports 6 languages:

- 🇬🇧 **English** (`en`) - Default language
- 🇫🇷 **French** (`fr`) - Primary campus language
- 🇪🇸 **Spanish** (`es`)
- 🇩🇪 **German** (`de`)
- 🇵🇹 **Portuguese** (`pt`)
- 🇨🇳 **Chinese** (`zh`)

## 🛠️ Technical Implementation

### i18next Configuration

The internationalization system is configured in `src/i18n.ts`:

```typescript
import i18n from 'i18next';
import { initReactI18next } from 'react-i18next';
import * as Localization from 'expo-localization';

// Import translation resources
import en from '../locales/en/translation.json';
import fr from '../locales/fr/translation.json';
import es from '../locales/es/translation.json';
import de from '../locales/de/translation.json';
import pt from '../locales/pt/translation.json';
import zh from '../locales/zh/translation.json';

const resources = {
  en: { translation: en },
  fr: { translation: fr },
  es: { translation: es },
  de: { translation: de },
  pt: { translation: pt },
  zh: { translation: zh }
};

i18n
  .use(initReactI18next)
  .init({
    resources,
    lng: Localization.locale.split('-')[0], // Auto-detect system language
    fallbackLng: 'en',
    interpolation: {
      escapeValue: false
    },
    react: {
      useSuspense: false
    }
  });

export default i18n;
```

### Expo Localization Integration

The app automatically detects the user's system language using `expo-localization`:

```typescript
import * as Localization from 'expo-localization';

// Auto-detect system language
const systemLanguage = Localization.locale.split('-')[0];

// Fallback to English if system language not supported
const initialLanguage = resources[systemLanguage] ? systemLanguage : 'en';
```

## 📁 Translation File Structure

Translation files are organized in the `locales/` directory:

```
locales/
├── en/
│   ├── translation.json      # Main translations
│   ├── common.json          # Common UI elements
│   ├── auth.json            # Authentication screens
│   ├── services.json        # Campus services
│   └── errors.json          # Error messages
├── fr/
│   ├── translation.json
│   ├── common.json
│   ├── auth.json
│   ├── services.json
│   └── errors.json
└── [other languages...]
```

### Translation JSON Structure

Example translation file structure:

```json
{
  "common": {
    "welcome": "Welcome",
    "loading": "Loading...",
    "error": "An error occurred",
    "retry": "Retry",
    "save": "Save",
    "cancel": "Cancel"
  },
  "auth": {
    "login": "Sign In",
    "register": "Sign Up",
    "email": "Email",
    "password": "Password",
    "forgotPassword": "Forgot Password?",
    "loginError": "Invalid email or password"
  },
  "home": {
    "title": "Home",
    "weather": {
      "title": "Weather",
      "loading": "Loading weather..."
    },
    "restaurant": {
      "title": "Restaurant",
      "lunch": "Lunch",
      "dinner": "Dinner",
      "noMenu": "No menu available"
    },
    "washingMachine": {
      "title": "Washing Machines",
      "available": "Available",
      "occupied": "Occupied",
      "outOfOrder": "Out of Order"
    }
  },
  "services": {
    "title": "Services",
    "restaurant": "Restaurant",
    "washingMachines": "Washing Machines",
    "clubs": "Clubs",
    "games": "Games"
  }
}
```

## 🔧 Usage in Components

### useTranslation Hook

The `useTranslation` hook is used throughout the app for accessing translations:

```typescript
import { useTranslation } from 'react-i18next';

export const ExampleComponent = () => {
  const { t } = useTranslation();

  return (
    <View>
      <Text>{t('common.welcome')}</Text>
      <Button title={t('common.save')} onPress={handleSave} />
    </View>
  );
};
```

### Translation with Parameters

Support for dynamic content injection:

```typescript
// Translation with parameters
const { t } = useTranslation();

// In translation file:
// "welcome_user": "Welcome, {{username}}!"

return (
  <Text>{t('welcome_user', { username: user.name })}</Text>
);
```

### Pluralization Support

i18next supports pluralization for different languages:

```json
{
  "itemCount": "{{count}} item",
  "itemCount_plural": "{{count}} items"
}
```

```typescript
// Usage
<Text>{t('itemCount', { count: items.length })}</Text>
```

### Namespace Organization

Organize translations by feature using namespaces:

```typescript
// Load specific namespace
const { t } = useTranslation('auth');

// Access auth-specific translations
<Text>{t('login')}</Text> // auth:login
```

## 🌐 Crowdin Integration

The app uses Crowdin for collaborative translation management.

### Translation Workflow

1. **Source Updates**: Developers update English translations
2. **Crowdin Sync**: Changes are pushed to Crowdin platform
3. **Community Translation**: Volunteers translate to other languages
4. **Review Process**: Native speakers review translations
5. **Download**: Approved translations are pulled back to the app

### Crowdin Configuration

```yaml
# crowdin.yml
project_id: "transat"
api_token_env: "CROWDIN_API_TOKEN"
base_path: "."

files:
  - source: "/locales/en/**/*.json"
    translation: "/locales/%two_letters_code%/**/*.json"
    ignore:
      - "node_modules/**/*"
```

### Contributing Translations

Community members can contribute translations through the Crowdin project:

**Crowdin Project**: [https://crowdin.com/project/transat](https://crowdin.com/project/transat)

## 📱 Language Switching

### Runtime Language Switching

Users can change the app language through settings:

```typescript
import i18n from '@/src/i18n';

export const LanguageSelector = () => {
  const { t } = useTranslation();
  const currentLanguage = i18n.language;

  const changeLanguage = (languageCode: string) => {
    i18n.changeLanguage(languageCode);
    // Optionally persist the choice
    AsyncStorage.setItem('user_language', languageCode);
  };

  return (
    <Picker
      selectedValue={currentLanguage}
      onValueChange={changeLanguage}
    >
      <Picker.Item label="English" value="en" />
      <Picker.Item label="Français" value="fr" />
      <Picker.Item label="Español" value="es" />
      <Picker.Item label="Deutsch" value="de" />
      <Picker.Item label="Português" value="pt" />
      <Picker.Item label="中文" value="zh" />
    </Picker>
  );
};
```

### Persistent Language Settings

Store user language preference locally:

```typescript
import AsyncStorage from '@react-native-async-storage/async-storage';

// Save language preference
const saveLanguagePreference = async (language: string) => {
  await AsyncStorage.setItem('user_language', language);
};

// Load language preference on app start
const loadLanguagePreference = async () => {
  const savedLanguage = await AsyncStorage.getItem('user_language');
  if (savedLanguage && resources[savedLanguage]) {
    i18n.changeLanguage(savedLanguage);
  }
};
```

## 🎯 Best Practices

### Translation Keys

1. **Hierarchical Structure**: Use nested keys for organization
   ```json
   {
     "screens": {
       "home": {
         "title": "Home",
         "subtitle": "Welcome back"
       }
     }
   }
   ```

2. **Descriptive Naming**: Use clear, descriptive key names
   ```json
   {
     "button_save_profile": "Save Profile",
     "error_network_connection": "Network connection failed"
   }
   ```

3. **Context Indication**: Include context in key names
   ```json
   {
     "modal_title_delete_account": "Delete Account",
     "page_title_user_settings": "User Settings"
   }
   ```

### Component Guidelines

1. **Extract All Text**: Never hardcode text in components
   ```typescript
   // ❌ Bad
   <Text>Welcome to Transat</Text>

   // ✅ Good
   <Text>{t('welcome_message')}</Text>
   ```

2. **Use Meaningful Defaults**: Provide fallback text
   ```typescript
   <Text>{t('welcome_message', 'Welcome')}</Text>
   ```

3. **Handle Missing Translations**: Graceful degradation
   ```typescript
   const title = t('page_title') || 'Default Title';
   ```

### Cultural Considerations

1. **Date/Time Formatting**: Use locale-specific formatting
   ```typescript
   import { format } from 'date-fns';
   import { fr, en, es } from 'date-fns/locale';

   const formatDate = (date: Date, language: string) => {
     const locales = { fr, en, es };
     return format(date, 'PPP', { locale: locales[language] });
   };
   ```

2. **Number Formatting**: Respect locale conventions
   ```typescript
   const formatNumber = (number: number, language: string) => {
     return new Intl.NumberFormat(language).format(number);
   };
   ```

3. **Text Direction**: Support RTL languages (future consideration)

## 🔄 Translation Updates

### Adding New Translations

1. **Add to English Source**:
   ```json
   {
     "new_feature": {
       "title": "New Feature",
       "description": "This is a new feature"
     }
   }
   ```

2. **Update Crowdin**: Push changes to translation platform

3. **Use in Components**:
   ```typescript
   <Text>{t('new_feature.title')}</Text>
   ```

### Translation Validation

Automated checks for translation completeness:

```typescript
// Check for missing translations
const validateTranslations = (baseLanguage: object, targetLanguage: object) => {
  const missingKeys = [];
  // Compare translation objects
  // Report missing keys
  return missingKeys;
};
```

## 📊 Translation Statistics

### Current Translation Coverage

- 🇬🇧 English: 100% (Source language)
- 🇫🇷 French: ~95% (Primary target)
- 🇪🇸 Spanish: ~85%
- 🇩🇪 German: ~80%
- 🇵🇹 Portuguese: ~75%
- 🇨🇳 Chinese: ~70%

### Quality Metrics

- **Consistency**: Term glossary maintained
- **Context**: Screenshots provided for translators
- **Reviews**: Native speaker validation
- **Updates**: Regular synchronization with development

---

**Next Steps**: Learn about the backend integration and API services in [Services & APIs](Services-and-APIs) documentation. 