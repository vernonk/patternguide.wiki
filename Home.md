## PatternGuide Documentation Syntax

PatternGuide's documentation syntax is heavily based on [KSS](http://warpspire.com/kss/syntax/) (Knyle Style Sheets), but extended to more than just CSS documentation. PatternGuide's documentation syntax is meant to cover the entirety of the system. The goal, to create a living style guide tied to in-code documentation as well as Markdown files you determine.

The approach to documentation inside PatternGuide has been one focused on integrating the process into normal workflows, whenever possible. This is easier on the development side. However, interesting features in PatternGuide (annotations layer) that are easily driven within Markdown documentation make the process easy for interaction and visual designers to add specs and integrate as part of their normal workflows.

While PatternGuide does its best to not define specific coding structures or methodologies, there is a specific directory structure that things follow in order for the whole system to operate.

### Directory and File structure of an item (element, module, pattern)

In this example, we'll use the `checkbox` element of the `form` elements group.

```text
| --src/
|    |--elements/
|         |--forms/
|             |--checkbox/
|                 |--docs/
|                 |--scripts/
|                     |--checkbox.js
|                 |--styles/
|                     |--checkbox.scss
|                     |--variables.scss
|                 |--tests/ # Working on how to be open to user-preferred solutions, plugin approach?
|                 |--view/
|                     |--checkbox.ejs # Many supported templating frameworks
|                 |--config.hson
```



