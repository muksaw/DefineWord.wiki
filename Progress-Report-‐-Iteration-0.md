# Written by : Mukul, Johnston
## A google chrome extension has a few important components.. 
- Manifest file (manifest.json) **started**
    - most crucial file for any Chrome extension. It contains metadata about the extension, such as its name, version, description, permissions, and the 
      files it uses.
- Background Script (background.js) **started**
    - runs in the background and can handle events such as extension installation, browser actions, or messages from other parts of the extension.
- Popup File (popup.html) **started**
    - the HTML file for the extension's popup UI, which appears when the extension icon is clicked.
- Popup Script (popup.js) **started**
    - JavaScript to handle the functionality and user interactions in the popup.
- Icon Files (icon.png, icon16.png, icon48.png, icon128.png)
    - Images used for the extension's icon. Different sizes are used in different parts of the browser.
- Service Worker (service_worker.js): **included**
    - used for background tasks and handling events in Manifest V3.

## Optional Components: 
- Content Script (content.js, but not necessary for the functionality of this application)
    - scripts that run in the context of web pages. They can read and modify the DOM of the pages the extension interacts with.
- Options Page (options.html, options.js):
    - An HTML page for the extension's settings interface.

# Example Directory:

![Example Directory](https://github.com/muksaw/DefineWord/blob/main/images/exampledirectory.PNG?raw=true)
