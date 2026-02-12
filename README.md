

# 🎲 Dice Roll App – Flutter

A simple and interactive **Flutter dice rolling application** that generates a random dice face each time the user presses the **Roll Dice** button.

This project demonstrates the fundamentals of **Flutter UI, state management, and asset handling** in a beginner-friendly way.

---

## 📱 App Overview

The Dice Roll App displays a dice image and changes the dice face randomly whenever the user taps the **Roll Dice** button.

This project is designed to help beginners understand:

* Flutter widget structure
* Stateful vs Stateless widgets
* setState() and UI rebuilds
* Asset image handling
* Basic app theming

---

## ✨ Features

* 🎲 Random dice number generation (1–6)
* 🖼 Dynamic dice image update
* 🎨 Material 3 themed UI
* 🔄 Instant UI rebuild using `setState()`
* 📦 Local image assets integration

---

## 🧠 How It Works

1. The app starts with dice face **1** displayed.
2. When the user presses **Roll Dice**, the app:

   * Generates a random number between 1 and 6
   * Updates the dice image dynamically
   * Rebuilds the UI automatically

Randomization is handled using Dart’s built-in:

```dart
Random().nextInt(6) + 1;
```

---

## 🧩 App Structure

Main components in `main.dart`:

### DiceRollApp (StatelessWidget)

* Root widget of the app
* Configures MaterialApp and theme

### DiceRollHome (StatefulWidget)

* Displays dice and button
* Stores current dice value in state

### rollDice() Function

* Generates random number
* Updates UI using `setState()`

---

## 🛠 Technology Stack

| Category      | Technology |
| ------------- | ---------- |
| Framework     | Flutter    |
| Language      | Dart       |
| UI Design     | Material 3 |
| Randomization | dart:math  |

---

## 📂 Assets Setup

Make sure dice images are placed in:

```
assets/images/
```

Example image names:

```
dice_1.png
dice_2.png
dice_3.png
dice_4.png
dice_5.png
dice_6.png
```

And declared in **pubspec.yaml**:

```yaml
flutter:
  assets:
    - assets/images/
```

---

## 🚀 How to Run the Project

### 1️⃣ Get dependencies

```bash
flutter pub get
```

### 2️⃣ Run the app

```bash
flutter run
```

---

## 🎯 Learning Outcomes

This project helped in understanding:

* Flutter app structure
* Stateful widgets and UI rebuilds
* Button interactions and event handling
* Asset image integration

---

## 📌 Future Improvements

* Dice roll animation 🎬
* Sound effects 🔊
* Dark mode 🌙
* Multiple dice support 🎲🎲

---


