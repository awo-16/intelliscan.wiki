# Page 1: Overview & Technical Details

## Project Overview

IntelliScan Mobile is an AI-powered mobile network diagnostic tool designed for students, network engineers, and IT professionals. It allows users to understand their network environment, identify open service ports, and learn basic networking concepts safely and locally.

### Key Principles:
* Local network scanning only (no external IPs by default)
* AI-powered, human-readable interpretations
* Safe, anonymized summaries
* Mobile-first design

### Architecture

The app is built with:
* Android Studio (Narwhal 2025.1.3)
* Kotlin / Java for app logic
* Android Gradle Plugin (AGP) 8.9.3
* OkHttp for HTTP network requests
* Gemini API for AI summarization
* Target SDK: 36, Min SDK: 26

### Core Components:
`MainActivity.java` main interface and orchestrates tests (Ping, Port Scan, Speed Test)
`GeminiClient.java` handles calls to the Gemini summarization API
`GeminiCallback.java` interface for asynchronous AI summary callbacks

### Layouts:
activity_main.xml (portrait/vertical)
activity_main_land.xml (horizontal/landscape)

### Resources: 
buttons, background, and app icon

### Screenshot
![Main](https://github.com/awo-16/intelliscan/blob/main/main_activity_layout.png)