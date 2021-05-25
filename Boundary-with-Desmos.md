> Keep in mind that many features of this extension rely on unofficial, undocumented, or unstable parts of Desmos.

This page documents what DesModder depends on.

DesModder interacts through three dependencies: `window.require`, `window.Calc`, and the page's CSS. It also requires certain elements to observe and inject views into.

## `window.require`

This is how Desmos loads modules (maybe [Almond](https://github.com/requirejs/almond)?). DesModder wraps it in `desmosRequire` to handle differences in load order, but it's exactly the same. DesModder requires the following modules:

- `dcgview`: DCGView is Desmos's fork of React, which DesModder uses for rendering, including using Desmos's view components:
  - `require("dcgview").Components`: `For`, `Switch`, `If`, and `IfElse` inside view components
  - `dcgview-helpers/checkbox`: a checkbox
  - `dcgview-helpers/mathquill-view`: a math field
  - `dcgview-helpers/static-mathquill-view`: a static math field (cannot be edited)
  - `shared-components/tooltip`: tooltip
- `keys`: used as utilities to handle keystrokes
- `jquery`: standard jQuery, used mostly in DesModder for simplifying event handlers
- `main/mathquill-operators`: used to get the replace bar looking right

## `window.Calc`

This is the main hook to control Desmos's internals. The interface is defined at the bottom of [src/globals/Calc.ts](https://github.com/DesModder/DesModder/blob/main/src/globals/Calc.ts).

DesModder uses the [official API](https://www.desmos.com/api/v1.7/docs/index.html) whenever possible, but sometimes it reaches into internals:

- `setState(state)` and `getState()` are supposed to be treated opaquely, but they are not.
- `Calc.selectedExpressionId` is not officially documented
- DesModder uses the following attributes of `Calc.controller` for consistency:
   ```js
   controller: {
     getPillboxBackgroundColor(): string;
     isGraphSettingsOpen(): boolean;
     dispatch(e: DispatchedEvent): void;
     getExpressionSearchStr(): string;
     dispatcher: {
       register(func: (e: DispatchedEvent) => void): DispatchListenerID;
       unregister(id: DispatchListenerID): void;
     };
     getItemModel(id: any): ItemModel;
     stopPlayingSimulation(): void;
     stopAllSliders(): void;
     isKeypadOpen(): boolean;
     getKeypadHeight(): number;
     isDegreeMode(): boolean;
     getExpressionSearchOpen(): boolean;
   };
   ```

## The page's CSS

DesModder uses existing Desmos CSS classes (prefixed with `dcg-`), avoiding custom styling and adhering to Desmos's style whenever possible. If these styles change significantly, the appearance of DesModder might break.