# Screen Recorder & Playwright Generator

A Chrome Extension that records user interactions on web pages and converts them into Playwright test scripts.

## Features

- 🎬 **Record User Interactions**: Captures clicks, typing, navigation, and other user actions
- 📝 **Real-time Transcript**: Shows human-readable descriptions of recorded actions
- ⚠️ **Uncertain Selector Detection**: Flags actions with potentially unreliable selectors
- 💾 **Download Transcripts**: Export recorded actions as text files
- 🎭 **Playwright Test Generation**: Convert recordings into executable Playwright test scripts
- 🚀 **Easy Deployment**: Load directly in Chrome Developer Mode

## Installation

### Method 1: Load as Unpacked Extension (Recommended for Development)

1. **Download or Clone** this repository to your local machine
2. **Open Chrome** and navigate to `chrome://extensions/`
3. **Enable Developer Mode** by toggling the switch in the top-right corner
4. **Click "Load unpacked"** and select the folder containing this extension
5. **Pin the extension** to your toolbar for easy access

### Method 2: Manual Installation

1. Extract all files to a folder on your computer
2. Open Chrome and go to `chrome://extensions/`
3. Enable "Developer mode"
4. Click "Load unpacked" and select the extension folder
5. The extension icon should appear in your toolbar

## Usage

### Recording Interactions

1. **Navigate** to any webpage you want to record
2. **Click the extension icon** in your toolbar to open the popup
3. **Click "Start Recording"** to begin capturing interactions
4. **Perform actions** on the webpage (click, type, navigate, etc.)
5. **Click "Stop Recording"** when finished

### Viewing and Managing Recordings

- **Live Transcript**: See recorded actions in real-time with timestamps
- **Action Count**: Track how many interactions have been recorded
- **Warnings**: Review any uncertain selectors that may need attention
- **Clear**: Reset the recording to start fresh

### Exporting and Converting

- **Download Transcript**: Export the recording as a text file
- **Generate Playwright**: Convert the recording into a Playwright test script
- **Copy Code**: Copy the generated test code to your clipboard

## File Structure

```
screen-recorder-extension/
├── manifest.json          # Extension configuration
├── popup.html            # Extension popup interface
├── popup.css             # Popup styling
├── popup.js              # Popup functionality
├── background.js         # Service worker
├── content.js            # Content script for DOM interaction
├── recorder.js           # Recording logic
├── converter.js          # Playwright test generation
├── icons/                # Extension icons
└── README.md             # This file
```

## Supported Actions

- **Clicks**: Mouse clicks on buttons, links, and other elements
- **Typing**: Text input in form fields and text areas
- **Navigation**: Page navigation and URL changes
- **Form Submission**: Form submissions and button clicks
- **Scrolling**: Page scrolling events
- **Keyboard**: Special key presses (Enter, Escape, Tab, etc.)

## Selector Generation

The extension generates multiple types of selectors in order of reliability:

1. **ID selectors** (`#element-id`)
2. **Data attributes** (`[data-testid="value"]`)
3. **Role attributes** (`[role="button"]`)
4. **Name attributes** (`[name="field-name"]`)
5. **Type attributes** (`[type="submit"]`)
6. **Placeholder attributes** (`[placeholder="Enter text"]`)
7. **Class selectors** (`.class-name`)
8. **Text content** (`button:has-text("Click me")`)
9. **Nth-child selectors** (`div:nth-child(2)`)

## Generated Playwright Tests

The extension generates Playwright test scripts with:

- **Proper imports** and test structure
- **Navigation commands** to the recorded page
- **Action commands** for each recorded interaction
- **Comments** explaining each action
- **Warnings** for uncertain selectors
- **Best practices** for test reliability

### Example Generated Test

```javascript
import { test, expect } from '@playwright/test';

test('test_example_com_login_2024_01_15', async ({ page }) => {
  // Navigate to the recorded page
  await page.goto('https://example.com/login');
  
  // Action 1: Type "user@example.com" in input[name="email"]
  await page.fill('[name="email"]', 'user@example.com');
  
  // Action 2: Type "password123" in input[name="password"]
  await page.fill('[name="password"]', 'password123');
  
  // Action 3: Click on button[type="submit"]
  await page.click('button[type="submit"]');
  
  // ⚠️ WARNING: This selector may be unreliable
  // Action 4: Click on .dashboard-link
  await page.click('.dashboard-link');
});
```

## Troubleshooting

### Extension Not Working

1. **Refresh the page** after starting recording
2. **Check console** for any error messages
3. **Reload the extension** in `chrome://extensions/`
4. **Ensure permissions** are granted for the current site

### Recording Issues

1. **Start recording** before performing actions
2. **Wait for page load** before interacting
3. **Check for uncertain selectors** in the warnings section
4. **Clear and restart** if recording seems stuck

### Playwright Generation Issues

1. **Verify selectors** in the generated code
2. **Update selectors** that are marked as uncertain
3. **Add waits** for dynamic content if needed
4. **Test the generated script** in your Playwright environment

## Permissions

This extension requires the following permissions:

- **activeTab**: To interact with the current tab
- **storage**: To save recording data
- **scripting**: To inject content scripts
- **tabs**: To manage tab states
- **<all_urls>**: To work on any website

## Privacy

- **No data collection**: All recordings are stored locally
- **No external requests**: The extension doesn't send data anywhere
- **Local storage only**: All data remains on your device
- **No tracking**: No user behavior is tracked or analyzed

## Development

### Building from Source

1. Clone the repository
2. Make your changes
3. Load the extension in Chrome Developer Mode
4. Test your changes
5. Reload the extension to see updates

### Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## License

This project is open source and available under the MIT License.

## Support

For issues, questions, or contributions, please visit the project repository or create an issue.

---

**Note**: This extension is designed for development and testing purposes. Always review generated test scripts before using them in production environments.
# sturdy-robot
