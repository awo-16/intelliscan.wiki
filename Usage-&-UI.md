# Page 2: Usage & UI

## App Interface:

The main screen contains three primary buttons:
1. Ping: check reachability and response times for a host
2. Port Scan: scan local device or remote host for common open ports
3. Speed Test: download speed measurement via fast.com

The output area is scrollable and displays raw results followed by a Gemini summary:
* Summaries are concise, human-readable, and safe for non-technical users
* Uses 80% opaque background for readability

### UI Notes:
* Buttons are padded for accessibility
* Scrollable output avoids cutting off long network results
* Supports portrait and landscape orientations

## Vertical Layout:
![Main Activity](https://github.com/awo-16/intelliscan/blob/main/main_activity_layout.png)

## Landscape Layout:
![Main Landscape](https://github.com/awo-16/intelliscan/blob/main/main_activity_layout2.png)

## User Workflow:
1. Tap Ping → see reachability results + Gemini summary
2. Tap Port Scan → choose local gateway or enter a remote host → see open/closed ports + Gemini summary
3. Tap Speed Test → measure download speed + Gemini summary