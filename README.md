


# vGHC Meeting Slot Checker

## Prerequisites
1. **Install Node.js** (v18 or newer recommended)
2. **Windows OS** (for sound notification)

## Setup Steps
1. Download or clone this repository.
2. Open PowerShell or Command Prompt in the project folder:
	`C:\Users\chand\Downloads\vGHC-Slot-Checker-main`
3. Install dependencies:
	```powershell
	npm install puppeteer
	```
4. Run the script:
	```powershell
	node checkRequestMeeting.js
	```

## Functionality
- The script uses Puppeteer to open a browser and check all company booths for available meeting slots every 5 minutes, indefinitely.
- You must log in manually in the browser window when prompted, then press Enter in the terminal to continue.
- If at least 1 company has an enabled "Request Meeting" slot, you will hear the Windows "chimes" sound and see an alert in the terminal.
- Results are saved to `request_meeting_results.json` after each check.
- No user data (cookies, profiles) is stored between runs; you will need to log in each time.

## Output
- **ENABLED**: The request meeting button is open for booking.
- **DISABLED**: The button exists but is not enabled.
- **NO BUTTON**: No request meeting button found for that company.

## Notes
- Enable cookies in your browser so you do not need to repeatedly log in during a session.
- The script uses Windows PowerShell to play the sound notification (`C:\Windows\Media\chimes.wav`).
- If you do not hear the sound, check your system volume and look for any "Sound error" messages in the terminal.
- To delete any previously stored user data, remove the `user_data` folder from the project directory (if present).

## All the best!
