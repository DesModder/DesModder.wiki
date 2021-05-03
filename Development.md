# Development

## Setup

1. Remove the existing extension to avoid conflict. If you plan to be editing DesModder, I suggest opening a [separate Chrome profile](https://support.google.com/chrome/answer/2364824) so that you still have the stable extension in your main profile when you need it.
2. Make sure you have `git` and `npm` installed.
3. Run `git clone --recurse-submodules https://github.com/jared-hughes/DesModder` to download the latest commit
4. Navigate to the directory, then run `npm install` to install dependencies
5. Run `npm run build` to build.
6. Load the unpacked extension in the `dist/` folder through the directions at https://developer.chrome.com/docs/extensions/mv2/getstarted/#manifest (see "load unpacked")

## Making Changes

First follow the instructions above in Setup.

1. Make sure you have the prettier and Typescript packages installed for your editor.
   - For Atom, these are `prettier-atom` and `atom-typescript`
   - I believe VS Code comes bundled with Typescript support. Its Prettier extension seems to be called "Prettier - Code Formatter"
2. Open the DesModder directory in your editor.
3. Open the file `src/plugins.ts` for this example.
4. Find the line that starts `const _plugins = {`, and add an extra newline after the opening brace. Prettier should automatically remove that unneeded newline.
5. Remove the `.id` from the next line. Typescript should tell you "A computed property name must be of type 'string', 'number', 'symbol', or 'any'."
6. If both of these worked, then you are ready to start development. Run `npm run dev` to start the development server. You should get no errors.
7. You should have loaded the unpacked extension based on the instructions in "Setup." Check that it works by opening https://desmos.com/calculator.
8. Back in `src/plugins.ts`, delete one of the lines declaring a plugin, for example delete `[duplicateHotkey.id]: duplicateHotkey,`
9. Reload the extension by opening the URL `chrome://extensions` and clicking the reload extension button
10. Refresh the Desmos page. The plugin should now be removed from the list.

### Recommended workspace setup

I suggest using three workspaces (virtual desktops) for convenience.

- In the first workspace, open your code editor, documentation, etc.
- In the second workspace, have terminal open (running `npm run dev`) and the chrome://extensions page
- In the third workspace, open the test Desmos page

Setting it up this way forces you to remember to reload the extension every time (as you transition from workspace 1 to 3 through workspace 2), and it let you see any errors in the terminal during the same transition.

### Changing submodules

WORK IN PROGRESS, along with other details, see https://github.com/jared-hughes/DesModder/issues/74.

To add a new submodule, run:

```
git submodule add https://github.com/jared-hughes/desmodder-find-replace src/plugins/find-replace
```

To update a submodule to the most recent commit, run:

```
git submodule update --remote wolfram2desmos
```

or equivalent for other module names. This should only be done when submodules changed.

More information at https://git-scm.com/book/en/v2/Git-Tools-Submodules.