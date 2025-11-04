# Snip URL

A Google Chrome extension that helps you save and manage important URLs. Perfect for bookmarking important links or saving LinkedIn profile URLs for future reference.

## Description

Snip URL is a simple and efficient Chrome extension that allows you to:
- **Save the current tab's URL** with one click
- **Manually add URLs** by typing them
- **View all saved links** as clickable items
- **Delete all saved URLs** when needed

The extension uses browser localStorage to persist your saved URLs, so they remain available even after closing the browser.

## Features

- 🎯 **Save Current Tab**: Quickly save the URL of the currently active tab
- ✏️ **Manual Input**: Add any URL by typing it into the input field
- 📋 **View Saved Links**: See all your saved URLs in a clean, organized list
- 🔗 **Clickable Links**: Open saved URLs directly in a new tab
- 🗑️ **Delete All**: Clear all saved URLs with one click
- 💾 **Persistent Storage**: Your saved URLs are stored locally and persist across browser sessions

## Installation

### From Source

1. Clone or download this repository
2. Open Chrome and navigate to `chrome://extensions/`
3. Enable **Developer mode** (toggle in the top right corner)
4. Click **Load unpacked**
5. Select the `snip_url` directory
6. The extension should now appear in your Chrome toolbar

## Usage

1. **Click the extension icon** in your Chrome toolbar to open the popup
2. **Save Current Tab**:
   - Navigate to the page you want to save
   - Click the extension icon
   - Click the **SAVE TAB** button
3. **Manually Add URL**:
   - Type or paste the URL into the input field
   - Click **SAVE INPUT**
4. **View Saved Links**:
   - All saved URLs will appear in the list below the buttons
   - Click any link to open it in a new tab
5. **Delete All Links**:
   - Click **DELETE ALL** to remove all saved URLs

## Use Cases

- Save important URLs for quick access later
- Bookmark LinkedIn profile URLs for networking purposes
- Keep track of useful resources or articles
- Store URLs you want to revisit later

## Technical Details

- **Manifest Version**: 3
- **Permissions**: `tabs` (to access current tab URL)
- **Storage**: Uses browser localStorage to persist saved URLs
- **Styling**: Custom CSS with Minecraft-inspired font

## Project Structure

```
snip_url/
├── manifest.json    # Extension configuration
├── index.html       # Popup UI
├── index.js         # Extension logic
├── styles.css       # Styling
├── icon.png         # Extension icon
└── README.md        # This file
```

## License

This project is open source and available for personal use.

