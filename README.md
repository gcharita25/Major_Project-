# Email Summarizer Chrome Extension

A Chrome extension that integrates with Gmail to provide AI-powered email summaries using Ollama. This extension helps users quickly understand the content of their emails by generating concise summaries directly within Gmail.

## Features

- 🤖 AI-powered email summarization using Ollama
- 📧 Seamless Gmail integration
- 🚀 Quick access through browser extension popup
- ⚡ Real-time email content processing
- 🔒 Local AI processing for privacy

## Prerequisites

Before you begin, ensure you have the following installed:
- [Google Chrome](https://www.google.com/chrome/) browser
- [Ollama](https://ollama.ai/) running locally
- Node.js (for development)

## Installation

### Development Setup

1. Clone this repository:
   ```bash
   git clone [your-repo-url]
   cd chrome_extension_email_summary
   ```

2. Install and configure Ollama:
   ```bash
   # Follow Ollama installation instructions at https://ollama.ai/
   
   # Start Ollama with CORS enabled for the extension
   OLLAMA_ORIGINS=chrome-extension://* ollama serve
   
   # Pull the required model (in a new terminal)
   ollama pull phi4
   ```

   > **Important**: Always start Ollama with CORS enabled as shown above, otherwise the extension won't be able to communicate with Ollama.

3. Load the extension in Chrome:
   - Open Chrome and navigate to `chrome://extensions/`
   - Enable "Developer mode" in the top right
   - Click "Load unpacked"
   - Select the root directory of this project

## Project Structure

```
chrome_extension_email_summary/
├── manifest.json        # Extension configuration
├── popup.html          # Extension popup interface
├── scripts/
│   ├── background.js   # Service worker for background tasks
│   ├── gmail-content.js # Gmail page integration
│   ├── popup.js        # Popup functionality
│   └── services/       # Service modules
├── styles/             # CSS stylesheets
└── README.md          # Documentation
```

## Development Guide

### Architecture Overview

The extension consists of several key components:
1. **Popup Interface**: The main user interface for interacting with the extension
2. **Content Script**: Injects into Gmail to access and process email content
3. **Background Service Worker**: Handles background tasks and communication
4. **Gmail Service**: Manages Gmail-specific functionality

### Local Development

1. **Making Changes**:
   - Modify files in the `scripts/` or `styles/` directories
   - The extension will need to be reloaded in Chrome after changes
   - Click the refresh icon in `chrome://extensions/` to reload

2. **Testing**:
   - Test the extension on Gmail
   - Check browser console for errors
   - Verify Ollama connectivity

3. **Debugging Tips**:
   - Use `console.log()` for debugging
   - Check the background service worker in Chrome DevTools
   - Monitor network requests to Ollama

### Security Considerations

- The extension requires permissions for Gmail and local Ollama server
- All AI processing happens locally through Ollama
- No data is sent to external servers
- CSP is configured for security in `manifest.json`

## Troubleshooting

Common issues and solutions:

1. **Ollama Connection Issues**:
   - Ensure Ollama is running locally
   - Check if it's accessible at `http://localhost:11434`
   - Verify network permissions in manifest.json

2. **Gmail Integration Problems**:
   - Refresh Gmail page after loading the extension
   - Check console for content script errors
   - Verify Gmail permissions in manifest.json

## Contributing

1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Push to the branch
5. Create a Pull Request

## License

[Your License Here]

## Support

For support, please [create an issue](your-repo-issues-url) in the repository.

## Release Process

This extension uses GitHub Actions for automated versioning and package creation. The process works as follows:

1. When code is pushed to the `main` branch:
   - Version number in `manifest.json` is automatically incremented
   - A new ZIP package is created
   - A new GitHub release is created with the package attached

To create a new release:
1. Push your changes to the `main` branch
2. GitHub Actions will automatically:
   - Bump the patch version (e.g., 1.0.0 → 1.0.1)
   - Create a ZIP file of the extension
   - Create a new GitHub release with the ZIP attached
3. The release ZIP file can be used to:
   - Upload to the Chrome Web Store
   - Install the extension locally in developer mode

> **Note**: The release workflow ignores changes to markdown files and GitHub Actions configurations to prevent infinite loops. 