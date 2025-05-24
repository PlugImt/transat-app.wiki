# User Interface & Design

## 🎨 Design System Overview

Transat 2.0 features a modern, accessible, and responsive design system built with NativeWind (Tailwind CSS for React Native) and custom components.

## 🌈 Theme System

### Color Palette
The app supports both light and dark themes with automatic system preference detection.

#### Primary Colors
- **Brand Colors**: Campus-inspired color scheme
- **Accent Colors**: Interactive elements and highlights
- **Semantic Colors**: Success, warning, error, and info states
- **Neutral Colors**: Text, backgrounds, and borders

### Typography Scale
- **Headings**: Multiple sizes for hierarchical content
- **Body Text**: Readable sizes for content
- **Captions**: Secondary information
- **Interactive**: Buttons and links

### Theme Provider
```typescript
// src/themes/useThemeProvider.ts
export const useTheme = () => {
  // Theme context hook providing:
  // - Current theme (light/dark)
  // - Theme switching functionality
  // - Color tokens
  // - Typography scales
}
```

## 🧩 Component Library

### Layout Components

#### Page Component
Base layout wrapper for all screens with consistent padding and safe area handling.

```typescript
import Page from "@/components/common/Page";

<Page>
  {/* Screen content */}
</Page>
```

#### Button Component
Versatile button component with multiple variants and states.

```typescript
import { Button } from "@/components/common/Button";

<Button 
  variant="primary" 
  size="medium"
  onPress={handlePress}
>
  Button Text
</Button>
```

### Navigation Components

#### Bottom Tabs
Custom bottom tab navigation with icons and labels.

#### Stack Navigation
Screen-to-screen navigation with customizable headers.

### Widget System

#### Home Widgets
Customizable dashboard widgets for the home screen:

1. **Weather Widget** (`WeatherWidget`)
   - Current weather conditions
   - Location-based forecasts
   - Loading skeleton (`WeatherSkeleton`)

2. **Restaurant Widget** (`RestaurantWidget`)
   - Daily menu display
   - Meal times (lunch/dinner)
   - Loading state (`RestaurantWidgetLoading`)

3. **Washing Machine Widget** (`WashingMachineWidget`)
   - Machine availability status
   - Real-time updates
   - Loading state (`WashingMachineWidgetLoading`)

#### Widget Customization
Users can reorder and enable/disable widgets through the customization modal:

```typescript
import WidgetCustomizationModal from "@/components/common/WidgetCustomizationModal";

<WidgetCustomizationModal
  visible={showModal}
  widgets={availableWidgets}
  onSave={handleSave}
  onClose={handleClose}
/>
```

### Form Components

#### Input Fields
Consistent input styling with validation states:
- Text inputs
- Secure text entry (passwords)
- Multi-line text areas
- Picker components

#### Form Validation
Integration with React Hook Form and Zod for type-safe validation:

```typescript
import { useForm } from "react-hook-form";
import { zodResolver } from "@hookform/resolvers/zod";
import { z } from "zod";

const schema = z.object({
  email: z.string().email(),
  password: z.string().min(8)
});

const { control, handleSubmit } = useForm({
  resolver: zodResolver(schema)
});
```

### Feedback Components

#### Loading States
Multiple loading patterns:
- **Skeleton Loaders**: Content placeholders
- **Spinners**: Activity indicators
- **Progress Bars**: Task progress

#### Alerts & Notifications
- Toast messages
- Modal dialogs
- Inline alerts

### Animation Components

#### Lottie Animations
Custom animations for enhanced user experience:
- Loading animations
- Success/error states
- Onboarding sequences

#### Reanimated Components
Smooth transitions and interactions:
- Gesture handling
- Layout animations
- Custom transitions

## 🎯 Design Patterns

### Responsive Design
- Adaptive layouts for different screen sizes
- Flexible typography scaling
- Touch-friendly interaction targets

### Accessibility
- Screen reader support
- Semantic markup
- Keyboard navigation
- Color contrast compliance

### Performance Optimization
- Lazy loading components
- Image optimization
- Efficient re-renders with React.memo
- Virtualized lists for large datasets

## 💫 Styling Approach

### NativeWind Integration
Tailwind CSS classes adapted for React Native:

```typescript
import { View, Text } from "react-native";

export const ExampleComponent = () => (
  <View className="flex-1 bg-white dark:bg-gray-900 p-4">
    <Text className="text-lg font-semibold text-gray-800 dark:text-white">
      Styled with NativeWind
    </Text>
  </View>
);
```

### Custom Styling Utilities
Helper functions for consistent styling:

```typescript
// Utility classes for common patterns
const cardStyles = "bg-white dark:bg-gray-800 rounded-lg p-4 shadow-sm";
const buttonStyles = "px-6 py-3 rounded-md font-medium";
```

### Design Tokens
Centralized design values:
- Spacing scale (4px base)
- Border radius values
- Shadow definitions
- Animation durations

## 🎨 Component Examples

### Card Component
```typescript
export const Card = ({ children, className, ...props }) => (
  <View 
    className={cn(
      "bg-white dark:bg-gray-800 rounded-lg p-4 shadow-sm border border-gray-200 dark:border-gray-700",
      className
    )}
    {...props}
  >
    {children}
  </View>
);
```

### Input Component
```typescript
export const Input = ({ label, error, ...props }) => (
  <View className="space-y-2">
    {label && (
      <Text className="text-sm font-medium text-gray-700 dark:text-gray-300">
        {label}
      </Text>
    )}
    <TextInput
      className={cn(
        "border border-gray-300 dark:border-gray-600 rounded-md px-3 py-2",
        "bg-white dark:bg-gray-800 text-gray-900 dark:text-white",
        error && "border-red-500"
      )}
      {...props}
    />
    {error && (
      <Text className="text-sm text-red-500">{error}</Text>
    )}
  </View>
);
```

## 🔧 Styling Configuration

### Tailwind Config
```javascript
// tailwind.config.js
module.exports = {
  content: ["./src/**/*.{js,jsx,ts,tsx}"],
  presets: [require("nativewind/preset")],
  theme: {
    extend: {
      colors: {
        primary: {
          50: "#f0f9ff",
          500: "#3b82f6",
          900: "#1e3a8a"
        }
      },
      fontFamily: {
        sans: ["Inter", "system-ui"],
        mono: ["JetBrains Mono", "monospace"]
      }
    }
  },
  plugins: []
};
```

### Global Styles
```css
/* src/app/global.css */
@tailwind base;
@tailwind components;
@tailwind utilities;

@layer base {
  * {
    @apply border-border;
  }
  
  body {
    @apply bg-background text-foreground;
  }
}
```

## 📱 Platform-Specific Considerations

### iOS Design Guidelines
- Native-feeling navigation
- Platform-appropriate icons
- iOS-specific styling patterns

### Android Material Design
- Material Design 3 components
- Android-specific behaviors
- Platform UI conventions

### Cross-Platform Consistency
- Shared component logic
- Platform-specific styling
- Consistent user experience

## 🎨 Design Resources

### Icon System
- **Lucide React Native**: Primary icon library
- **Expo Vector Icons**: Additional platform icons
- Custom SVG icons for brand elements

### Font System
- System fonts for optimal performance
- Custom fonts for brand identity
- Proper font loading and fallbacks

### Image Handling
- Optimized image formats
- Responsive image loading
- Placeholder and error states

---

**Next Steps**: Learn about the app's navigation system in [Navigation & Routing](Navigation-and-Routing) documentation. 