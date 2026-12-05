# skimSight
An application for reading text with desired speed using RSVP and ORP (centered red letter)

MVP:

1. Upload screen.
User has to be able to upload files with URL or using file explorer. 
Application should support txt, rtf, doc, docx extensions.
After successful upload user is redirected to available texts screen with viewport on new file.


2. Available texts screen.
User has to be able to 
*see the list of texts he has uploaded
text should have a progress bar on the background of a name, how much is already read
*redact names 
*apply basic sorts (alphabet, size, date of upload)
*delete with confirmation
*pin and unpin them to the top



3. Reading screen.
User has to be able:
*start reading/scrolling with countdown
*scroll paused text
*pause text. 
ON_PAUSE options:
*scroll back/forth with < and > buttons (default 500 words)
*unable autoincrement speed
*change speed up/down by 2% per tap with << >> buttons and type in input field exact value
Application should: 
*bookmark progress every (default = 15 seconds) if not paused
*bookmark progress when paused
*pause reading/scrolling when user uses buttons on botton menu


4. Settings:
*Default starting playback speed
*Default playback speed (they are different if user prefers to start slower to get used to speed)
*Countdown timer to start reading after pause
*Bookmark time
*Autoincrement ON/OFF
*Autoincrement speed (grayed when OFF)
*Auto-navigate to new upload (default ON)

5. Navigation. 
Small navigation panel is visible on all screens. On reading screen only when unpaused.