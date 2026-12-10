# Ketosis-Assistant

An Android app that estimates basal metabolic rate (BMR) and suggests daily calorie and macro targets for a ketogenic diet.

<img src="https://imgur.com/W6T29HF.jpg" width="350" alt="Ketosis-Assistant">

## Features

- BMR estimate using the Mifflin-St Jeor equation
- Calorie target adjusted for activity level, with a 600 calorie deficit
- Protein, fat, and carbohydrate targets in grams

## Usage

1. Enter your name, age, weight (lb), and height (cm).
2. Select one activity level.
3. Tap **Calculate** to see your results.

<p>
  <img src="https://imgur.com/EDMbXQv.jpg" width="250" alt="Input screen">
  <img src="https://imgur.com/abiVk4O.jpg" width="250" alt="Results screen">
</p>

## Built With

Java, Android SDK (min API 16, target API 29), Gradle

## Getting Started

```bash
git clone https://github.com/tphira612/Ketosis-Assistant.git
```

Open the folder in Android Studio, let Gradle sync, and run on a device or emulator. The project uses Android Gradle Plugin 3.5.1, so newer versions of Android Studio may ask you to upgrade it.

## Limitations

- BMR currently uses the male formula only.
- All fields and an activity level are required.

## Project Layout

- `app/`: Android application
- `KetoAssistantPrototype/`: initial Java prototype
- `KetosisAssistantIcons/`: icon source files
