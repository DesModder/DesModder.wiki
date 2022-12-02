I use <http://github.com/jared-hughes/demin> to break each module of the bundled JS into its own file. So that tells you how to find the module names.

The following provides a good example of the workflow. Look through [the Babel Plugin Handbook](https://github.com/jamiebuilds/babel-handbook/blob/master/translations/en/plugin-handbook.md) if you want a primer on how Babel works.

Each module overridden is listed in `src/preload/moduleOverrides` (for the main thread overrides) or `src/preload/workerOverrides` (for overrides in the worker).

The naming system is to take the last path part from the end. E.g. `folder-view.ts` to represent `expressions/folder-view`. When it's ambiguous, we take extra parts, and use `__` (double underscore) for the path separator, e.g `main__controller.ts` to represent `main/controller`.

An a simple example of an override, see the override in `abstract-item.ts`. It uses the helper `withinFunctionAssignment` to replace `exports.getDisplayState = (something)` with `exports.getDisplayState = function (e) { return ... }`. You use `template.expression.ast` to produce a babel node from a plain string.

For a more complicated example, check the override in `actions__keyboard.ts`. 

The relevant excerpt of the file is

```js
function m(e) {
  if (!e.isInEditListMode()) {
    var l = e.getSelectedItem();
    if (l) {
      // ...
      if (List.getMissingVariablesForItem(l).length && e.areSlidersEnabled()) {
        return e.createSlidersForItem(
          l.id,
          List.getMissingVariablesForItem(l).concat("")
        );
      }
      // ...
    }
  }
}
```

I use [astexplorer.net](http://astexplorer.net) to look at the AST for this piece of code. You can set it to use the same parser (@babel/parser) that the module overrides use. The goal is to edit the condition of the if statement. First you have to locate the relevant if statement, since there's many in the file. The part of the override that does this is

```ts
ReturnStatement(path: babel.NodePath<t.ReturnStatement>) {
  const returned = path.node.argument;
  if (
    returned &&
    t.isCallExpression(returned) &&
    t.isMemberExpression(returned.callee) &&
    t.isIdentifier(returned.callee.property, {
      name: "createSlidersForItem",
    })
  )
}
```
What does this do? It's defines the property `ReturnStatement`, which gets called on every return statement that the program reaches as it's traversing the module code. It checks that the value of the returned thing is
 - a call expression
 - whose callee (function) is a member expression (something of the form `A.B`)
 - such that the property (`B`) is an identifier with name `createSlidersForItem`

These conditions are only met on a single ReturnStatement in the `actions/keyboard` module (you can verify this by Ctrl+F for "createSlidersForItem"), so we know we found the right statement.

For modifying the if statement, the next part of code comes into play, which I've commented to explain.

Keep in mind the goal is to replace
```js
List.getMissingVariablesForItem(l).length && e.areSlidersEnabled()
// replace with:
(List.getMissingVariablesForItem(l).length && e.areSlidersEnabled()) && !window.DesModder.controller.isErrorHidden(l.id);
```

```ts
// Find the IF statement we care about, as the parent of the return statement
const ifStatement = path.parentPath;
// Going up two more parents gets us to the `if (l)`
// We need this to find the name of the variable `l`, which
// we will use as `itemModel` later
const itemModelIf = ifStatement.parentPath?.parentPath?.node;
// If the Desmos bundled code doesn't change, then this if condition
// would always return true because we know these are if statements
// But we include these checks to reduce errors and appease the
// Typescript compiler.
if (t.isIfStatement(ifStatement.node) && t.isIfStatement(itemModelIf)) {
  // The nodes are mutable, so we just replace the test
  // of ifStatement with the replacement
  // Note the use of %%oldCondition%%: this inserts the
  // node given by `oldCondition` in the template arg
  ifStatement.node.test = template.expression(
    `%%oldCondition%% && !window.DesModder.controller.isErrorHidden(%%itemModel%%.id)`
  )({
    // oldCondition is:
    //   List.getMissingVariablesForItem(l).length && e.areSlidersEnabled()
    // but future re-bundles could change the variable
    // "e" or the variable "List," so it's easiest to
    // just include the entire condition
    oldCondition: ifStatement.node.test,
    // itemModel is the variable `l` from earlier
    itemModel: itemModelIf.test,
  });
}
```

Note that we assumed the names of no variables besides `window.DesModder`. This helps for stability. If Desmos adds a new variable defined before `l`, then `l` will change to `m`. So we have to detect the value of `l` using `itemModelIf`.

The dependencyNameMap is used to get the names of required modules. In this case, we could use `dependencyNameMap["./list"]` to get the variable that represents the `List` dependency (which is actually a single-variable name like `c` in the original Desmos bundle). We use `./list` because that's how it was imported: `import * as List from './list'`

For an example that actually uses `dependencyNameMap`, see `expressions-options-menu-view`:

```ts
export default (dependencyNameMap: DependencyNameMap) =>
  withinFunctionAssignment("getSections", (func: t.FunctionExpression) => {
    func.body.body.unshift(
      template.statement(`
        if (%%Expression%%.isInequality(this.model) && DesModder.controller.isGlesmosMode(this.model.id)) {
          return ['fill'];
        }
      `)({
        Expression: dependencyNameMap["graphing-calc/models/expression"],
      })
    );
  });
```

This prepends (unshifts) a node representing the following code to the body of the function defined in `exports.getSections = function() {here}`
```js
if (
  e.isInequality(this.model) && 
  DesModder.controller.isGlesmosMode(this.model.id)
) {
  return ['fill'];
}
```
The advantage of using `dependencyNameMap` is that we know the name representing `Expression` (here `e`) was assigned earlier like `e = require("graphing-calc/models/expression")`