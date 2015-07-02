## PatternGuide Documentation Syntax

PatternGuide's documentation syntax is meant to cover the entirety of the system. The goal, to create a living style guide tied to in-code documentation as well as Markdown files you decide on, with menu systems based on your easy configurations.

The approach to documentation inside PatternGuide has been one focused on integrating the process into normal workflows, whenever possible. This is easier on the development side. However, interesting features in PatternGuide (annotations layer, designer UI tool, etc) that are easily driven within Markdown documentation make the process easy for interaction and visual designers to add specs and integrate as part of their normal workflows.

While PatternGuide does its best to not define specific coding structures or methodologies, there are certain directory (and some file) structures that things follow in order for the whole system to operate.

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

#### `docs/`

The `docs/` directory can hold a series of Markdown documentation files and resources. These assets can be named and stored according to your preferences. Each Markdown file, has access to YAML style configuration blocks that can go at the top of each file. Here's an example:

```markdown
---
docType: annotations
linkText: Usage
pageTitle: Usage patterns of checkboxes
---

# Start of my doc file

```

There are currently 3 planned properties to be supported in this block:

* **docType** | String | default: normal | "normal", "annotations"
  * "annotations" type will open alternate features inside of the documentation to allow visual and interaction designers the ability to add on-screen annotation layers to examples and prototypes. This will be more heavily documented as the functionality is completed.
* **linkText** | String | default: "Link Text"
  * Text string to be used as the text for the menu item.
* **pageTitle** | String | default: linkText
  * Text string to be used for the page `<title>`. Defaults to the value of `linkText`.

#### `scripts/`

The `scripts/` directory is meant to hold any JavaScript assets for the specific item in question. PatternGuide tries to take an unbiased approach into how you develop your specific JavaScript modules. We do use webpack to pull everything together. Check out the [motivation behind webpack](http://webpack.github.io/docs/motivation.html) as to why.

Due to PatternGuide's use of webpack, you can use CommonJS or AMD style modules. You can also feel free to simply go old school if you don't want to pack pieces up (although I advise against that). We won't dive in to the overall syntax behind these here. A good place to start would be learning more about [what webpack it is](http://webpack.github.io/docs/what-is-webpack.html).

##### Specific Documentation Syntax in your JavaScript

To be biased in coding style, it's important that any in-code pieces used to drive the living style guide are pulled from documentation patterns rather than coding conventions. In an attempt to follow common styles, PatternGuide's documentation syntax follows a similar tagging format [found in DocumentJS](http://documentjs.com/docs/documentjs.tags.html) but will not initially be as verbose. Visit the [[Inline Documentation Tags]] page to learn about all the specific documentation tags.

#### `styles/`

While you can have any number of Sass files in your styles directory (and plain 'ol CSS should work for you as well if you roll that way), there are **2 specific files** that PatternGuide does require in order to bring everything together.

##### `itemname.scss`

The first file needed is the one specific to the item itself. Whether this be just a file of `@import`'s or this your main style file, it simply is required to have a known point of source reference. 

##### `variables.scss`

Each and every item that should leverage the designer tool, should include a `variables.scss` file. The variables in this file will be used as those values that designers have access to update and change via the designer tool. Abstract what pieces you can to allow for easier collaboration, and better long term maintenance of the overall library.