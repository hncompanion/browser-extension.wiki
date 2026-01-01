### TODO: When adding new models
Add/remove models in all three places together:
* Options UI: update the provider’s <select> options in src/entrypoints/options/index.html and ensure loadSettings()/saveSettings() in options.js handle the new value (defaults, selected option).
* Content-side config: add the model ID to getModelConfiguration() in src/entrypoints/content/hnenhancer.js with sensible token/temperature defaults.
* Defaults: if it should be the out-of-box default, update DEFAULT_SETTINGS in src/entrypoints/background/index.js and the default selected <option> in the options UI.

---

#### Debugging tips
* ***Logging*** - Use the existing storage flag: in the background Service Worker console (or options page DevTools), run await browser.storage.local.set({ loggerEnabled: true }); (or chrome.storage.local.set). Reload the page/worker; Logger.refreshEnabled() will pick it up and logging stays on until you set it back to false.
* ***Settings*** - To check the settings, call `await chrome.storage.sync.get()` in the extension’s Service Worker console (Chrome: chrome://extensions → Inspect
   views → Service Worker;
* To manage extensions in Firefox, navigate to `about:debugging#/runtime/this-firefox`
* 