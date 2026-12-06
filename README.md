# skimSight
An application for reading text with desired speed using RSVP and ORP (centered red letter)

MVP:

1. Upload screen.
*User has to be able to upload files with URL or using file explorer or paste raw text directly via clipboard / text input.
URL should point to a direct downloadable file
If user uses clipboard / text input then file is offered to create for them. If denied create *.txt file in sandbox. Make this clarification in extra popup with tick "don't ask me again".
*Application should support txt, epub, pdf, and docx extensions.
*After successful upload user is redirected to available texts screen with viewport on new file when 'Auto-navigate to new upload' is ON; otherwise stay on Upload screen and show a success banner.


2. Available texts screen. (Default homescreen).
User has to be able to 
*See the list of texts he has uploaded, with last opened file highlighted
*See an Empty State with an 'Upload your first text' button when the list is empty as call to action. Button redirects to upload screen.  
text should have a progress bar on the background of a name, how much is already read
*edit titles 
*apply basic sorts (alphabet, size, date of upload, default: last read)
*delete with confirmation
If the deleted text was the currently active text in the Reader, clear the active Reader state so the Reading tab becomes disabled/hidden.
*pin and unpin them to the top (pinned titles are always on top sorted between them by the same rule)



3. Reading screen.
User has to be able:
*start reading/scrolling with countdown
*Scroll paused text
Meaning: "Scrub through paused text via a slider or vertical/horizontal swipe gesture
*Tap anywhere on the reading canvas to toggle Play/Pause.
ON_PAUSE options:
*Jump back/forth with < and > buttons (default 50 words) with animation if the amount of words is less then 200.
*Toggle autoincrement speed
*Change speed up/down by N words per minute(default 10) per tap with << >> buttons and type in input field exact value
Application should: 
*Bookmark progress every (default = 15 seconds) if not paused
*Bookmark progress when paused
*Save progress on app background/minimize (`AppState` change).
*Pause reading/scrolling when user uses buttons on botton menu


4. Settings:
*Default starting playback speed
*Default playback speed (they are different if user prefers to start slower to get used to speed)
*Warm-up ramp duration (default 10 seconds) — time it takes to smoothly accelerate from Starting Speed to Target Playback Speed.
*Jump back/forth length with < and > buttons
*Speed change per tap with << >> default 10 words per minute.
*Countdown timer to start reading after pause
*Bookmark time
*Autoincrement ON/OFF
*Autoincrement speed (grayed when OFF) default 10 and time (default 30 seconds).
Hint: the amount of words per minute will be increased by 10 every 30 seconds.
*Auto-navigate to new upload (default ON)
*Auto-create files from clipboard inputs (Default OFF)
*Don't show confirmation when saving file from clipboard inputs denied. (Default OFF)

5. Navigation. 
Small navigation panel is visible on all screens. "On reading screen, show navigation ONLY when PAUSED."

Tools: 
- React Native
- TypeScript
- Expo (Managed Workflow + Prebuild/CNG)
- Expo Router
- Zustand
- MMKV (`react-native-mmkv`) + Expo SQLite
- React Native `StyleSheet` (with centralized theme tokens)
- React Native Reanimated + Gesture Handler
- React Hook Form + Zod
- Jest + React Native Testing Library (RNTL) + Maestro