Tags are PatternGuide's way of allowing inline comments within your Sass or JavaScript files to be part of the overall living style guide. This method of documentation is important, as it brings the maintenance of the style guide itself directly into the code being worked on. Granted, there will be additional documentation that is written. However, if common code commenting styles are followed a wealth of information can be automatically exposed for any consumer of your library (including yourself).

## Supported Comment Tag Styles

PatternGuide parses your source file documentation to pull together various dynamic pieces. Don't worry about all of your comments falling into these patterns. Comment your code just as you always have. Only when you want to define something as a piece of living documentation, follow the PatternGuide tag syntax. 

The following comment syntax styles are supported:

* **HTML Comment Syntax (multiline supported):** `<!-- @tagname -->`
* **Single line comments:** `// @tagname`
* **Multiline Comments:** Common multiline comment styles are supported

## A quick example

Here is a quick example of using tags in a Sass file. This same approach would apply to your JavaScript and View files as well.

```scss
/**
@version 1.0.1
@description
Manageable by designers and developers from a simple UI
that generates based off of comment structures in your Sass
Anything included in a multiline comment, like this one, that starts with 2 **
will be treated as content.
Multiline breaks start a new paragraph of content.

@authors [ "Vernon Kesner" ]
@modifiers [
  {
    state: ".icon:hover",
    description: "Icon hover state for CTA buttons"
  }
]
**/

/**
@body
# Some actual page content
This is all treated like Markdown.
**/

```

# General Tags

These tags are supported in all inline file types.

### @authors

Promotes who authored and has worked on an item.

parameters | type  | default | description
---------- | ----- | ------- | ----------------------
authors    | Array | `[]`    | Array of author names.

### @body

Any content following the @body tag is treated as Markdown and is displayed after the title, meta, description, signature and any API related content in the style guide.

### @compatibility

Provides a summary of browser and/or device support this item in question provides.

parameters    | type   | default      | description
------------- | ------ | ------------ | ----------------------
compatibility | String | `"Untested"` | Text that describes what type of browser and/or device support a user should expect to receive.

### @deprecated

parameters | type   | default | description
---------- | ------ | ------- | ----------------------
version    | String | `""`    | Specifies a deprecation warning for an item based on a particular version.
descripton | String | `""`    | Text that describes the deprecation.

### @description

Any content following the @description tag is treated as Markdown and is displayed immediately after the title and meta information of the item.

The description should be plain, and easy to read and understand. It should clearly explain the context at hand, giving guidance towards an easier path through the particular piece in question.

### @experimental

Indicate a feature, or item, as experimental. This can be useful when adding new patterns before launch, or during A/B testing efforts.

parameters  | type               | default  | description
----------  | ------------------ | -------- | ----------------------
description | String             | `""`     | Text that describes the nature of the experiment.

### @iframe

Inserts an iframe into the style guide page.

parameters | type   | default | description
---------- | ------ | ------- | ----------------------
src        | String | `""`    | Adds an iframe to the style guide page.
height     | Number | `300`   | Specifies the height of the included iframe.

### @inherits

Shows that the currently documented section inherits from something else. This can be different depending upon the context. In JavaScript, this may be another constructor function. In Sass, this may be an extension of another selector or component.

parameters | type   | default | description
---------- | ------ | ------- | ----------------------
name       | String | `""`    | Text that specifies inheritance point.

### @link

Adds a link to the "links" section of the page.

parameters | type   | default | description
---------- | ------ | ------- | ----------------------
url        | String | `""`    | URL that link should point to
linkText   | String | `""`    | Text used for display of link

### @option

Details the properties of an object in a @param tag.

parameters  | type               | default  | description
----------  | ------------------ | -------- | ----------------------
type        | String             | `String` | Specifies the expected type for the option.
name        | String             | `""`     | Specifies the name of the option.
default     | __Option Defines__ | `""`     | Specifies the default value of the option.
description | String | `""`      | Text that describes the option.

### @param

Defines an expected parameter. This can be used for Sass mixins, JavaScript functions, as well as View certain template variables. Certain pieces of your view may simply use the @option tag to detail the option.

parameters  | type               | default  | description
----------  | ------------------ | -------- | ----------------------
type        | String             | `String` | Specifies the expected type for the parameter.
name        | String             | `""`     | Specifies the name of the parameter.
default     | __Option Defines__ | `""`     | Specifies the default value of the parameter.
description | String | `""`      | Text that describes the parameter.

### @property

Describes the property of an object.

parameters  | type               | default  | description
----------  | ------------------ | -------- | ----------------------
name        | String             | `""`     | Specifies the name of the option.
type        | String             | `String` | Specifies the expected type for the option.
displayName | String             | `""`     | Text to use as display text.

### @ticket

Reference number or string to ticket tracking software. Adds ability to create references to actual ticketed work in library.

parameters  | type               | default  | description
----------  | ------------------ | -------- | ----------------------
id          | String             | `""`     | Specifies the ticket id.
url         | String             | `""`     | Specifies a reference URL.
type        | String             | `""`     | Specifies ticketing system (e.g. "Jira")

# CSS / Sass Tags

The following tags are specific to your Sass or CSS files.

### @mixin

parameters | type   | default | description
---------- | ------ | ------- | ----------------------
name       | String | `""`    | Specifies a Sass mixin. A name should be provided.

### @modifiers

An array of Objects that contain two properties: 

1. **`state`**: The CSS selector for the particular modifier state (e.g. `:hover` or `.review:hover`).
2. **`description`**: Text that describes the particular modifier state

parameters | type   | default | description
---------- | ------ | ------- | ----------------------
modifiers  | Array  | `[]`    | Array that specifies various CSS modifier states.

# JavaScript Tags

The following tags are specific to your JavaScript files.

### @argument

Denotes an argument that is passed to a callback function. Use the @description tag to detail the argument.

parameters  | type               | default  | description
----------  | ------------------ | -------- | ----------------------
name        | String             | `""`     | Specifies the name of the argument.

### @constructor

Denotes a constructor function.

parameters  | type   | default         | description
----------- | ------ | --------------- | -------------------------------
name        | String | `Function.name` | The `name` parameter should be supplied if the function name cannot be determined normally.
displayName | String | `""`            | Alternate display name for style guide.

### @event

Denotes an event that is triggered by the JavaScript component. This event and its details will be added to the events section of the JavaScript portion of the style guide. This assumes DOM based event triggers, but could also be used in a larger dispatcher type environment (like a Flux setup) to detail various actions. Use the `@description` tag to detail other specifics like these.

parameters  | type   | default | description
----------- | ------ | --------| -------------------------------
name        | String | `""` | The event name that users can listen for
selector | String | `""` | Selector describing node where event will be triggered

### @function

Denotes a function or method

parameters  | type   | default         | description
----------- | ------ | --------------- | -------------------------------
name        | String | `Function.name` | The `name` parameter should be supplied if the function name cannot be determined normally.
displayName | String | `""`            | Alternate display name for style guide.

### @return

Describes a function's return value.

parameters  | type               | default  | description
----------  | ------------------ | -------- | ----------------------
type        | String             | `String` | Specifies the type of return value.
description | String             | `""`     | Text that describes the return value.

### @signature

Describes a signature for a function. There can be multiple signatures per function. If there are multiple signatures, please consider providing the optional `description` string.

parameters  | type               | default  | description
----------  | ------------------ | -------- | ----------------------
signature   | String             | `""`     | Example string of how a function should be invoked.
description | String             | `""`     | Text that describes the behavior of the signature.


