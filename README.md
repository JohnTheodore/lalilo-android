# Lalilo Android Wrapper

<p align="center">
  <img src="app/src/main/res/drawable/logo.png" width="300" alt="Lalilo Logo">
</p>

![Version](https://img.shields.io/badge/version-0.4-blue.svg)

A streamlined Android application that provides a native container for the Lalilo online learning platform.

## Overview

This project is a WebView-based Android application designed to provide a seamless experience for Lalilo users on Android devices.

## Current Version: 0.4
* Initial release of the Lalilo Android wrapper.
* Implementation of the native Speech Synthesis bridge.
* Custom adaptive launcher icon and splash screen.
* Refactored and cleaned up codebase.
* Full-screen (Edge-to-Edge) implementation.
* Updated branding and visual assets.
* **Battery Optimization:** Integrated lifecycle management to pause WebView processes when the app is in the background, significantly reducing battery drain.

## Key Features

*   **Native Speech Synthesis Bridge:** Implements a custom `AndroidSpeechSynthesis` bridge that polyfills the web `speechSynthesis` API using native Android TTS, ensuring that lesson narrations work reliably.
*   **Audio Context Management:** Includes specialized logic to handle and resume `Howler.js` and Web Audio contexts, bypassing standard browser restrictions on autoplay audio.
*   **Desktop Experience:** Uses a custom Desktop User Agent to ensure the full Lalilo web interface is rendered correctly on tablet devices.
*   **Modern Android UI:** Built with **Jetpack Compose** and **Material 3**, featuring full **Edge-to-Edge** support for an immersive learning environment.
*   **Performance Optimized:** Utilizes hardware acceleration and advanced WebView features like `DOCUMENT_START_SCRIPT` for early polyfill injection.

## Project Structure

*   `MainActivity.kt`: The main entry point using Compose to host the `WebView`.
*   `AndroidSpeechSynthesis.kt`: Native implementation of the Text-to-Speech bridge.
*   `res/`: Optimized resources including an adaptive launcher icon specifically tuned for the Pixel Tablet experience.

## Build Requirements

*   Android Studio Ladybug or newer.
*   Android SDK 34+.
*   Gradle 8.0+.

## How to Build

1. Clone the repository.
2. Open the project in Android Studio.
3. Run the `:app:assembleDebug` task or click the **Run** button in Android Studio.

## License

MIT License
