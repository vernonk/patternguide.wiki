Tags are PatternGuide's way of allowing inline comments within your Sass or JavaScript files to be part of the overall living style guide. This method of documentation is important, as it brings the maintenance of the style guide itself directly into the code being worked on. Granted, there will be additional documentation that is written. However, if common code commenting styles are followed a wealth of information can be automatically exposed for any consumer of your library (including yourself).

Here is a quick example of using tags in a Sass file. This same approach would apply to your JavaScript and View files as well.

```scss
// @version 1.0.1
// @description
// Various call-to-action buttons
// @authors [ "Vernon Kesner" ]
// @modifiers [
//  {
//    state: ".icon:hover",
//    description: "Icon hover state for CTA buttons"
//  }
// ]

```

## General Tags

These tags are supported in all inline file types.

### @authors

Promotes who authored and has worked on an item.

parameters | type  | default | description
---------- | ----- | ------- | ----------------------
authors    | Array | `[]`    | Array of author names.

### @body

Any content following the @body tag is treated as Markdown and is displayed after the title, meta, description, signature and any API related content in the style guide.

### @deprecated

parameters | type   | default | description
---------- | ------ | ------- | ----------------------
version    | String | `""`    | Specifies a deprecation warning for an item based on a particular version.
descripton | String | `""`    | Text that describes the deprecation.

### @description

Any content following the @description tag is treated as Markdown and is displayed immediately after the title and meta information of the item.

### @iframe

parameters | type   | default | description
---------- | ------ | ------- | ----------------------
src        | String | `""`    | Adds an iframe to the style guide page.
height     | Number | `300`   | Specifies the height of the included iframe.

### @link

Adds a link to the "links" section of the page.

parameters | type   | default | description
---------- | ------ | ------- | ----------------------
url        | String | `""`    | URL that link should point to
linkText   | String | `""`    | Text used for display of link


## CSS / Sass Tags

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


## JavaScript Tags

The following tags are specific to your JavaScript files.


@tag name    | parameters           | default         | description
------------ | -------------------- | --------------- | ----------- 
@constructor | name {STRING}        | `Function.name` | Denotes a constructor function, the `name` parameter should be supplied if the name cannot be determined normally.
@function    | name {STRING}        | `Function.name` | Denotes a function, the `name` parameter should be supplied if the name cannot be determined normally
             | displayName {STRING} | ""              | Alternative name to display in the style guide
@inherits    | name {STRING}        | `.constructor`  | Shows that the current function inherits from another function.   


