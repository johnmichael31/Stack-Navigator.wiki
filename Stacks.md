### **Stacks in React Native (React Navigation)**  

In React Native, **React Navigation** is a popular library used for handling navigation in apps. One of its primary navigators is the **Stack Navigator**, which allows you to navigate between screens in a hierarchical manner (like a stack of pages).  

---

### **Components Used in Stack Navigation**
Here are the main components involved in a **Stack Navigator**:

#### 1. **Stack Navigator (`createNativeStackNavigator` or `createStackNavigator`)**  
   - The **stack navigator** manages the navigation history of screens.
   - It allows users to go back to previous screens using gestures or buttons.

   **Example:**
   ```jsx
   import { createNativeStackNavigator } from '@react-navigation/native-stack';

   const Stack = createNativeStackNavigator();
   ```

---

#### 2. **Navigation Container (`NavigationContainer`)**  
   - The **NavigationContainer** is the main wrapper that holds the navigation system.
   - It should be placed at the root of your app.

   **Example:**
   ```jsx
   import { NavigationContainer } from '@react-navigation/native';

   function App() {
     return (
       <NavigationContainer>
         {/* Stack Navigator goes here */}
       </NavigationContainer>
     );
   }
   ```

---

#### 3. **Screen Component (`Screen`)**  
   - The **Screen** component defines different screens in your app.
   - Each screen is assigned a **name** and a corresponding **component**.

   **Example:**
   ```jsx
   <Stack.Screen name="Home" component={HomeScreen} />
   <Stack.Screen name="Details" component={DetailsScreen} />
   ```

---

### **Step-by-Step Installation of React Navigation in a React Native (Expo) App**
Follow these steps to install and set up React Navigation **with Expo**.

#### **Step 1: Install Dependencies**
Open your terminal inside your React Native project and run:

```sh
npm install @react-navigation/native
```

#### **Step 2: Install Required Packages**
After installing React Navigation, install the required dependencies:

```sh
npx expo install react-native-screens react-native-safe-area-context react-native-gesture-handler react-native-reanimated react-native-vector-icons @react-native-masked-view/masked-view
```

#### **Step 3: Install Stack Navigator**
To use the **Stack Navigator**, install the package:

```sh
npm install @react-navigation/native-stack
```

#### **Step 4: Setup Navigation Container**
Modify your `App.js` file:

```jsx
import React from 'react';
import { NavigationContainer } from '@react-navigation/native';
import { createNativeStackNavigator } from '@react-navigation/native-stack';
import HomeScreen from './screens/HomeScreen';
import DetailsScreen from './screens/DetailsScreen';

const Stack = createNativeStackNavigator();

export default function App() {
  return (
    <NavigationContainer>
      <Stack.Navigator>
        <Stack.Screen name="Home" component={HomeScreen} />
        <Stack.Screen name="Details" component={DetailsScreen} />
      </Stack.Navigator>
    </NavigationContainer>
  );
}
```

#### **Step 5: Create Screen Components**
Inside a `screens` folder, create the `HomeScreen.js` and `DetailsScreen.js` files.

📌 **HomeScreen.js**
```jsx
import React from 'react';
import { View, Text, Button } from 'react-native';

const HomeScreen = ({ navigation }) => {
  return (
    <View style={{ flex: 1, justifyContent: 'center', alignItems: 'center' }}>
      <Text>Home Screen</Text>
      <Button title="Go to Details" onPress={() => navigation.navigate('Details')} />
    </View>
  );
};

export default HomeScreen;
```

📌 **DetailsScreen.js**
```jsx
import React from 'react';
import { View, Text } from 'react-native';

const DetailsScreen = () => {
  return (
    <View style={{ flex: 1, justifyContent: 'center', alignItems: 'center' }}>
      <Text>Details Screen</Text>
    </View>
  );
};

export default DetailsScreen;
```

#### **Step 6: Run the App**
Now, start your Expo development server:

```sh
npx expo start
```

---

### **How It Works**
1. The `App.js` file sets up the **Stack Navigator** inside the `NavigationContainer`.
2. The **Home Screen** has a button that navigates to the **Details Screen**.
3. The **Details Screen** is displayed when the button is clicked.

---
