One big actor in this process is `calculator_desktop-[hash].js`, which defines a bunch of AMD modules. This just defines some functions, nothing gets called.

DesModder blocks `calculator_desktop-[hash].js` from loading at the start of the page. Desmos has another script element that uses `window.require` to actually run the modules to initialize the calculator. The module definitions never ran, so this throws an error.

Then DesModder scripts run:

1. document_start runs content script `preloadContent.js` 
2. `preloadContent.js` (compiled from `src/preload/content.ts`) injects `preloadScript.js` into the page 
3. `preloadScript.js` (compiled from `src/preload/script.ts`) does many things in order:

    a. overrides `window.ALMOND_OVERRIDES` to allow overriding Desmos's `define` calls

    b. obtains the URL of `calculator_desktop-[hash].js` and inserts this content into the page via a script element

    c. Once the main JS loads, it calls `runCalculator`, which runs approximately the same script as the original script element (which threw the error for missing `window.require`). But `calculator_desktop-[hash].js` is now loaded, so this doesn't throw an error. Additionally, `ALMOND_OVERRIDES` are defined, so DesModder can modify module definitions

    d. Send the message `get-script-url` to the content script, which sends back the extension-prefixed url that points to `script.js`. This is then inserted as a script element, so `script.js` runs.

4. `script.js` (compiled from `src/script.ts`) initializes model-view-controller of the main UI. This initializes plugins based on the user-saved config options