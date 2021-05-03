# Installation

You can install the stable version of DesModder directly from the [Chrome Web Store](https://chrome.google.com/webstore/detail/desmodder-for-desmos/eclmfdfimjhkmjglgdldedokjaemjfjp). DesModder is currently only supported for Google Chrome and related browsers such as Opera, Brave, Vivaldi, or Chromium (note that Video Creator does not work in Opera GX).

The extension updates every few weeks (see [DesModder releases page](https://github.com/jared-hughes/desmodder/releases) for a history).

If you want to get new features early, follow the below instructions. Keep in mind these may not work at all times:

1. Remove the existing extension to avoid conflict
2. Make sure you have `git` and `npm` installed.
3. Download the latest commit via the command `git clone --recurse-submodules https://github.com/jared-hughes/DesModder`
4. Navigate to the directory, then run `npm install` to install dependencies
5. Run `npm run build` to build.
6. Load the unpacked extension in the `dist/` folder through the directions at https://developer.chrome.com/docs/extensions/mv2/getstarted/#manifest (see "load unpacked")