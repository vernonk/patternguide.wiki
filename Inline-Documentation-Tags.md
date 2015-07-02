Tags are PatternGuide's way of allowing inline comments within your Sass or JavaScript files to be part of the overall living style guide. This method of documentation is important, as it brings the maintenance of the style guide itself directly into the code being worked on. Granted, there will be additional documentation that is written. However, if common code commenting styles are followed a wealth of information can be automatically exposed for any consumer of your library (including yourself).

@tag name    | parameters           | default         | description
------------ | -------------------- | --------------- | ----------- 
@authors     | authors {ARRAY}      | []              | Promotes who authored and has worked on an item.
@body        |                      |                 | Any content following the @body tag is treated as Markdown and is displayed after the title, meta, description, signature and any API related content in the style guide.
@deprecated  | version {STRING}     | ""              | Specifies a deprecation warning for an item based on a particular version.
|            | description {STRING} | ""              | Text that describes the deprecation.
@description |                      |                 | Any content following the @description tag is treated as Markdown and is displayed immediately after the title and meta information of the item.
@function    | name {STRING}        | `Function.name` | Denotes a function, the `name` parameter should be supplied if the name cannot be determined normally
             | displayName {STRING} | ""              | Alternative name to display in the style guide