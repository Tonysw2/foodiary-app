# Foodiary App

Foodiary is a mobile app for tracking meals. The user takes a photo or records an audio of a meal, and the app shows the foods identified, with the total calories, proteins, carbohydrates and fats.

This is a course project (JStack). This repository contains the mobile app, built with React Native and Expo. The backend is in [foodiary-api](https://github.com/Tonysw2/foodiary-api), and the app needs a deployed instance of it to work. The interface is in Brazilian Portuguese.

## Table of Contents

- [Features](#features)
- [How It Works](#how-it-works)
- [Technologies](#technologies)
- [Installation and Setup](#installation-and-setup)
- [Environment Variables](#environment-variables)

## Features

- **Step-by-Step Sign-Up:** Seven steps collect the goal, gender, birth date, height, weight, activity level and account data. The app then shows the daily goals calculated by the API.
- **Authentication:** Sign up, sign in and sign out. The session is stored on the device.
- **Meal Logging:** Take a photo or record an audio of up to 30 seconds, review it and send it.
- **Meal Details:** See the foods with their quantities, and the total calories and macros of the meal.
- **Daily History:** Move between days to see the meals of each one and the progress towards the daily goals.
- **Goals and Profile:** Edit the daily calories and macros, and the profile data.

## How It Works

1. The app asks the API to create a meal and receives a presigned URL.
2. The app uploads the photo or audio straight to S3, without passing through the API.
3. The API processes the file in the background. Meanwhile, the app checks the meal status every 2 seconds.
4. When processing succeeds, the app opens the meal details. If it fails, the app shows an error message.

The code is split into two folders. `src/app` has the API services, queries, navigation and authentication, and `src/ui` has the screens, components and styles. Changes to goals and profile appear on the screen before the API responds, and are undone if the request fails.

## Technologies

- **Language:** TypeScript
- **Framework:** React Native 0.81 with Expo SDK 54
- **Navigation:** React Navigation
- **Data Fetching:** TanStack Query and Axios
- **Forms and Validation:** React Hook Form and Zod
- **Device Features:** Expo Camera, Expo Audio and AsyncStorage
- **Tools and Libraries:**
  - Bottom Sheet
  - Moti
  - React Native SVG
  - Biome

## Installation and Setup

### Prerequisites

- Node.js 20.19.4 or later
- pnpm 10
- A deployed instance of [foodiary-api](https://github.com/Tonysw2/foodiary-api)
- An Android emulator, an iOS simulator or a device with a version of Expo Go that supports SDK 54

### Run

1. Install dependencies:
   ```bash
   pnpm install
   ```
2. Create a `.env` file in the project root with the URL of your API:
   ```bash
   EXPO_PUBLIC_API_URL=https://your-api-id.execute-api.us-east-1.amazonaws.com
   ```
3. Start the development server:
   ```bash
   pnpm start
   ```

To open the app directly on a platform, use `pnpm android` or `pnpm ios`. The iOS simulator requires macOS.

### Code Checks

```bash
pnpm biome:check
```

This command also fixes the files in `src`.

## Environment Variables

| Variable | Description |
| --- | --- |
| `EXPO_PUBLIC_API_URL` | Base URL of the deployed foodiary-api |
