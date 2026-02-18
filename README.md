# flutter_application_1
## Reflection

## Thinking Questions

### 1. Why does each Flutter screen usually use Scaffold?
Flutter screens use Scaffold because it provides the basic layout structure for a screen. With Scaffold, we can easily add common UI elements such as an AppBar, body content, floating action buttons, drawers, and snackbars.

### 2. What happens if Navigator.pop(context) is called in HomeScreen?
if Navigator.pop(context) is called in HomeScreen, the application will try to remove the current screen from the navigation stack. Since HomeScreen is usually the first or root screen, there is no previous screen to return to. As a result, the app may close or go back to the previous system screen.

### 3. Are these two MaterialPageRoute implementations equivalent? Why?
Yes, they are equivalent because both are used to navigate to another screen and provide the default Material transition animation. The difference is only in the code style, not in the behavior.

### 4. When should a screen use StatefulWidget instead of StatelessWidget?
A screen should use StatefulWidget when the UI needs to change based on user interaction or data updates. If the content is static, StatelessWidget is enough.


A new Flutter project.

WEEK 4

## 1. What confused me this week
At first, I was confused about how state actually works and why setState() is required for UI updates.

### 2. How state changed UI behavior
When setState() was called, the UI updated automatically based on the latest data. Without it, the screen did not refresh.

### 3. Errors I faced and solutions
I faced type errors and forgot to use setState(). I solved them by checking data types and ensuring UI updates were wrapped inside setState().

### 4. Differences between Stateful and Stateless
StatelessWidget is used for static UI, while StatefulWidget is used when the UI depends on changing data.