## Setup

1. Remove the existing extension to avoid conflict. If you plan to be editing DesModder, I suggest opening a [separate Chrome profile](https://support.google.com/chrome/answer/2364824) so that you still have the stable extension in your main profile when you need it.
2. Make sure you have `git` and `npm` installed.
3. Run `git clone --recurse-submodules https://github.com/jared-hughes/DesModder` to download the latest commit
   - If you forget to include `--recurse-submodules`, then run `git submodule update --init` to install submodules (the plugins).
4. Navigate to the directory, then run `npm install` to install dependencies
5. Run `npm run build` to build.
6. Load the unpacked extension in the `dist/` folder through the directions at https://developer.chrome.com/docs/extensions/mv2/getstarted/#manifest (see "load unpacked")

## Making Changes

First follow the instructions above in Setup.

1. Make sure you have the prettier and Typescript packages installed for your editor.
   - For Atom, these are `prettier-atom` and `atom-typescript`
   - I believe VS Code comes bundled with Typescript support. Its Prettier extension seems to be called "Prettier - Code Formatter"
2. [Fork](https://docs.github.com/en/github/getting-started-with-github/fork-a-repo) the DesModder repository to your GitHub account
2. Repeat the [Setup](#Setup) directions with your fork repository instead of the main GitHub repository
2. Open your fork of the DesModder directory in your editor.
3. Open the file `src/plugins.ts` for this example.
4. Find the line that starts `const _plugins = {`, and add an extra newline after the opening brace. Prettier should automatically remove that unneeded newline.
5. Remove the `.id` from the next line. Typescript should tell you "A computed property name must be of type 'string', 'number', 'symbol', or 'any'."
6. If both of these worked, then you are ready to start development. Run `npm run dev` to start the development server. You should get no errors.
7. You should have loaded the unpacked extension based on the instructions in "Setup." Check that it works by opening https://desmos.com/calculator.
8. Back in `src/plugins.ts`, delete one of the lines declaring a plugin, for example delete `[duplicateHotkey.id]: duplicateHotkey,`
9. Reload the extension by opening the URL `chrome://extensions` and clicking the reload extension button
10. Refresh the Desmos page. The plugin should now be removed from the list.

## Recommended workspace setup

I suggest using three workspaces (virtual desktops) for convenience.

- In the first workspace, open your code editor, documentation, etc.
- In the second workspace, have terminal open (running `npm run dev`) and the chrome://extensions page
- In the third workspace, open the test Desmos page

Setting it up this way forces you to remember to reload the extension every time (as you transition from workspace 1 to 3 through workspace 2), and it let you see any errors in the terminal during the same transition.

## Creating a plugin

In this section, we will create a plugin starting from a template. The plugin will simply change the displayed username in the top-right.

1. You should already have a fork of DesModder cloned to your computer
2. Create a new repository from [desmodder-template-plugin](https://github.com/jared-hughes/desmodder-template-plugin) with the green <kbd>Use this template</kbd> button. I will name my repository `desmodder-change-username`.
3. Navigate to your DesModder fork, then add your new repository as a submodule using

   ```
   git submodule add https://github.com/you/desmodder-change-username src/plugins/change-username
   ```
   
   The template should now be added within the `src/plugins` directory

4. Add the plugin. In `src/plugins.ts`, add `import changeUsername from "plugins/change-username/index"` near the top and `[changeUsername.id]: changeUsername,` in `_plugins` near the bottom.
   - after reloading the extension (assuming you're running `npm run dev`), a new plugin should appear in the list in [desmos.com/calculator](https://desmos.com/calculator).
5. Search for the word `template` in the plugin, and fix those items, including name, description, onEnable script, etc. [See an example](https://github.com/DesModder/desmodder-change-username)
   - again, reload the extension and try toggling the switch. The name in the top-right should change.
6. Update the plugin README.md
7. Commit within the plugin
   - `cd ~/DesModder/src/plugins/change-username`
   - `git add .`
   - `git commit -m "🎉 Create plugin"`
   - `git push`
8. Commit within your DesModder fork
   - This will add the submodule as a link
   - Suggested commit message: "🎉 Add Plugin: Change Username"
   - Remember to push
   - For an actual plugin, if it's at a stable spot, feel free to send a pull request

I follow [gitmoji.dev](https://gitmoji.dev/) for commit emoji to add a bit of fun to committing, though it is of course not necessary in your own plugins.

## Changing submodules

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