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

##### JavaScript Documentation Syntax

To be biased in coding style, it's important that any in-code pieces used to drive the living style guide are pulled from documentation patterns rather than coding conventions. In an attempt to follow common styles, PatternGuide's documentation syntax follows a similar tagging format [found in DocumentJS](http://documentjs.com/docs/documentjs.tags.html) but will not initially be as verbose. Visit the [[Inline Documentation Tags]] page to learn about all the specific documentation tags.

#### `styles/`

While you can have any number of Sass files in your styles directory (and plain 'ol CSS should work for you as well if you roll that way), there are **2 specific files** that PatternGuide does require in order to bring everything together.

##### `itemname.scss`

The first file needed is the one specific to the item itself. Whether this be just a file of `@import`'s or this your main style file, it simply is required to have a known point of source reference. 

##### `variables.scss`

Each and every item that should leverage the designer tool, should include a `variables.scss` file. The variables in this file will be used as those values that designers have access to update and change via the designer tool. Abstract what pieces you can to allow for easier collaboration, and better long term maintenance of the overall library.

##### CSS / Sass Documentation Syntax

To not intrude on your coding style, it's important that in-code pieces used to drive the living style guide are pulled from documentation patterns rather than coding conventions. As with JavaScript, PatternGuide's documentation syntax follows a tagging format to define what necessary pieces are included in the style guide. Visit the [[Inline Documentation Tags]] page to learn about all the specific documentation tags.

#### `tests/`

Proper unit testing and visual regression testing are a vital part of long-term, successful projects. We are currently determining the best approach that will let this be accessible and usable by folks with existing TDD/BDD testing suites. If you have any feedback or thoughts, I'd love to hear them!

#### `view/`

It's important to note the singular nature of the "view" directory. This could have been contained in a single file, but structurally makes more sense being separated like the other pieces. However, there is a key reason for a single nature to the directory.

Your view should be specific and individual to the item in context. If a secondary HTML source file is required, you have just created a new item. This should not be a new view context of this element. I understand if you disagree with this approach and way of thinking. My thoughts are that if you need a second view template, the structure of the first view is most likely an issue.

##### View filetype | `checkbox.ejs`

PatternGuide uses [consolidate.js](https://github.com/tj/consolidate.js/), a template engine consolidate library, internally with a custom helper that allows you to use [any template engine that consolidate.js supports](https://github.com/tj/consolidate.js/#supported-template-engines).

**\* Note:** Any template engine outside of ejs and lodash will need to be added to the `package.json` file as a dependency and installed.

##### View Documentation Syntax

Your view file will most likely include drop targets, as well as potential configuration data. As with the CSS and JavaScript documentation, PatternGuide supports inline documentation within your view files that will automatically be included in part of the living style guide. PatternGuide's documentation syntax follows a tagging format to define what necessary pieces are included in the style guide. Visit the [[Inline Documentation Tags]] page to learn about all the specific documentation tags.

#### `config.hson`

Each item will have a `config.hson` file. [HanSon](https://github.com/timjansen/hanson) is another way of writing JSON data files. As these files are used liberally throughout PatternGuide, it was important that we were able to have some human readable attributes to our configuration files. Unfortunately, JSON just doesn't give that to you out of the box. Depending on what section of the library you are tooling around with, the configuration file will include various bits of data. That documentation will live in the more specific section content. The goal is for these files to be UI editable at some point in the future.