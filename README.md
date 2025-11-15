
## TrafficEye

**TrafficEye** is a mobile application built with **React Native (Expo)** that transforms any smartphone into a real-time traffic monitoring unit. It captures video, extracts frames on-device, and streams them to a backend inference API for **live traffic congestion prediction**.

### Features

* **Real-time frame extraction** from the device camera
* **Continuous streaming** of images to a congestion-prediction API
* **Lightweight mobile CCTV-style workflow**
* **Cross-platform** (Android/iOS) using Expo
* Designed for **low-latency traffic monitoring** scenarios

### Tech Stack

* **React Native / Expo**
* **JavaScript**
* **Camera module** for video capture
* **HTTP streaming** to backend ML service

### 🧠 How It Works

1. App captures live video from the device camera
2. Frames are extracted at a configured interval
3. Each frame is sent to the backend prediction service
4. The server responds with congestion analysis results in real time

### 📂 Project Use Cases

* Traffic flow monitoring
* Low-cost smart city deployments
* Road congestion analysis
* Mobile or temporary surveillance setups


This is an [Expo](https://expo.dev) project created with [`create-expo-app`](https://www.npmjs.com/package/create-expo-app).

## Get started

1. Install dependencies

   ```bash
   npm install
   ```

2. Start the app

   ```bash
    npx expo start
   ```

In the output, you'll find options to open the app in a

- [development build](https://docs.expo.dev/develop/development-builds/introduction/)
- [Android emulator](https://docs.expo.dev/workflow/android-studio-emulator/)
- [iOS simulator](https://docs.expo.dev/workflow/ios-simulator/)
- [Expo Go](https://expo.dev/go), a limited sandbox for trying out app development with Expo

You can start developing by editing the files inside the **app** directory. This project uses [file-based routing](https://docs.expo.dev/router/introduction).

## Get a fresh project

When you're ready, run:

```bash
npm run reset-project
```

This command will move the starter code to the **app-example** directory and create a blank **app** directory where you can start developing.

## Learn more

To learn more about developing your project with Expo, look at the following resources:

- [Expo documentation](https://docs.expo.dev/): Learn fundamentals, or go into advanced topics with our [guides](https://docs.expo.dev/guides).
- [Learn Expo tutorial](https://docs.expo.dev/tutorial/introduction/): Follow a step-by-step tutorial where you'll create a project that runs on Android, iOS, and the web.

