---
description: Tutorial showing how to add a custom toolbarbutton to Thunderbird's main Toolbar using a WebExtension.
---

# Custom Toolbar Button Example

This tutorial shows how to create a simple WebExtension that adds a custom button to Thunderbird's main toolbar. This is a practical way to learn how to dynamically create and inject UI elements into Thunderbird.

## What You'll Build

A small extension that adds a "Quick Search" button to the toolbar. When clicked, it opens a panel where you can type a search query and jump to message results.

## Project Structure

Create a new folder for your extension with this structure:

```
quick-search/
├── manifest.json
├── icon.svg
├── popup.html
├── popup.css
└── background.js
```

## Step 1: The Manifest

Create `manifest.json`:

{% code title="manifest.json" %}
```json
{
  "manifest_version": 2,
  "name": "Quick Search",
  "version": "1.0",
  "description": "Adds a quick search button to the Thunderbird toolbar.",
  "author": "[Your Name]",
  "icons": {
    "48": "icon.svg"
  },
  "permissions": [
    "compose",
    "messages-read",
    "storage"
  ],
  "browser_action": {
    "default_icon": "icon.svg",
    "default_title": "Quick Search",
    "default_popup": "popup.html"
  },
  "background": {
    "scripts": ["background.js"]
  },
  "browser_specific_settings": {
    "gecko": {
      "id": "quicksearch@myextension.com",
      "strict_min_version": "128.0"
    }
  }
}
```
{% endcode %}

## Step 2: The Toolbar Button Icon

Create a simple `icon.svg`:

{% code title="icon.svg" %}
```xml
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 48 48">
  <circle cx="20" cy="20" r="15" fill="none" stroke="currentColor" stroke-width="4"/>
  <line x1="32" y1="32" x2="44" y2="44" stroke="currentColor" stroke-width="4" stroke-linecap="round"/>
</svg>
```
{% endcode %}

The `currentColor` CSS value ensures the icon adapts to the theme.

## Step 3: The Popup Panel

Create `popup.html`:

{% code title="popup.html" %}
```html
<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <link rel="stylesheet" href="popup.css">
</head>
<body>
  <div class="popup">
    <h3>Quick Search</h3>
    <input type="text" id="searchInput" placeholder="Search messages...">
    <button id="searchBtn">Search</button>
    <div id="results"></div>
  </div>
  <script src="popup.js"></script>
</body>
</html>
```
{% endcode %}

Create `popup.css`:

{% code title="popup.css" %}
```css
body {
  width: 300px;
  font-family: system-ui, sans-serif;
  padding: 10px;
}

h3 {
  margin: 0 0 10px;
  font-size: 14px;
}

input {
  width: 100%;
  padding: 6px;
  box-sizing: border-box;
  margin-bottom: 6px;
}

button {
  width: 100%;
  padding: 6px;
  cursor: pointer;
}

#results {
  margin-top: 8px;
  font-size: 12px;
  max-height: 150px;
  overflow-y: auto;
}

.result-item {
  padding: 4px;
  cursor: pointer;
  border-bottom: 1px solid #eee;
}

.result-item:hover {
  background: #e0e0e0;
}
```
{% endcode %}

Create `popup.js`:

{% code title="popup.js" %}
```javascript
document.getElementById('searchBtn').addEventListener('click', async () => {
  const query = document.getElementById('searchInput').value.trim();
  if (!query) return;

  const resultsDiv = document.getElementById('results');
  resultsDiv.textContent = 'Searching...';

  try {
    const messages = await browser.messages.search({
      query: query,
      maxMessages: 10
    });

    if (messages.length === 0) {
      resultsDiv.textContent = 'No results found.';
      return;
    }

    resultsDiv.innerHTML = '';
    for (const msg of messages) {
      const div = document.createElement('div');
      div.className = 'result-item';
      div.textContent = msg.subject;
      div.addEventListener('click', () => {
        browser.messages.display(msg.id);
        window.close();
      });
      resultsDiv.appendChild(div);
    }
  } catch (err) {
    resultsDiv.textContent = 'Error: ' + err.message;
  }
});
```
{% endcode %}

## Step 4: The Background Script

Create `background.js`:

{% code title="background.js" %}
```javascript
// Background script — listens for extension events
browser.browserAction.onClicked.addListener((tab) => {
  // The popup will open automatically; this handler can be used
  // for additional logic when the toolbar button is clicked
  // without a popup (if you remove default_popup from manifest).
});
```
{% endcode %}

## Step 5: Installing and Testing

1. Open Thunderbird and go to **Tools > Add-ons and Themes**.
2. Click the gear icon and select **"Debug Add-ons"**.
3. Click **"Load Temporary Add-on"**.
4. Select any file inside your `quick-search/` folder (e.g., `manifest.json`).
5. The extension loads immediately. You should see the search icon in the toolbar.
6. Click the icon to open the popup and test the search.

## Key Concepts

### Adding Buttons Dynamically

If you want to inject a button directly into the Thunderbird UI (rather than using the browser_action popup), you can use content scripts with DOM manipulation:

{% code title="content.js" %}
```javascript
// This runs in the context of the Thunderbird mail window
document.addEventListener('DOMContentLoaded', () => {
  const toolbars = document.querySelectorAll('#appMenu toolbarbutton');
  for (const toolbar of toolbars) {
    if (toolbar.id === 'toolbar-main') {
      const btn = document.createElement('toolbarbutton');
      btn.id = 'quick-search-btn';
      btn.className = 'toolbarbutton-1 chromeclass-toolbar-additional';
      btn.setAttribute('tooltiptext', 'Quick Search');
      btn.innerHTML = '<image class="toolbarbutton-icon"/> Quick';
      btn.addEventListener('command', () => {
        // Open a sidebar or custom panel
        alert('Quick Search clicked!');
      });
      toolbar.appendChild(btn);
      break;
    }
  }
});
```
{% endcode %}

### Adding the Content Script via Manifest

{% code title="manifest.json (with content_scripts)" %}
```json
{
  ...
  "content_scripts": [
    {
      "matches": ["*://mail.thunderbird.net/*"],
      "js": ["content.js"],
      "run_at": "document_idle"
    }
  ]
}
```
{% endcode %}

> **Note:** Content scripts in WebExtensions have limited access to Thunderbird's internal APIs. For deeper UI integration, consider using [Experiment APIs](https://developer.thunderbird.net/add-ons/mailextensions/experiments).

## Resources

- [Thunderbird WebExtension Examples](https://github.com/thunderbird/webext-examples)
- [Thunderbird WebExtension API Documentation](https://webextension-api.thunderbird.net/)
- [MDN WebExtension Documentation](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions)