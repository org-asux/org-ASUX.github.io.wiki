There are 3 ways for a user to interact with the code.

1. Via the Command-line, using the asux.js (or asux) command
2. Via 100% JavaScript, by creating a JSON object, **instead of** providing values on the command line
3. Via [100% Java only](https://github.com/org-asux/org-ASUX.github.io/wiki/Advanced-Topic:-100%25-Pure-Java-only) approach.


`const asux = require('asux');`<br>
`asux( cmdAsJson );`

`const cmdAsJson = {`<br>
    `cmdEnum: 'READ',`<br>
    `inputfile: '/tmp/i.yaml',`<br>
    `outputfile: '/user/me/project/newJson.json',`<br>
    `quoteType: "\"",`<br>
`};`

NOTE: For single quote, replace last line above with `quoteType: "'"`.  No no-quotes at all, use `quoteType: "none"`.  For "Folded" quotes, use `quoteType: ">"`, etc ..

Optional entries (for _ALL_ YAML-Commands) in the above JSON are:-

`    YAMLLibrary: 'SnakeYAML',`
    `verbose: false,`
    `showStats: false,`
    `offline: false`


Optional entry (for READ YAML-Command) is:-

`    projectionPath: '..'`

Optional entry (for INSERT & REPLACE YAML-Commands) is:-

`    insertFilePath: '/user/me/inputs/newJson.json'`

MACRO YAML-Command has a mandatory entry:

`    propertiesFilePath: '/user/me/properties/KVPairs.txt'`

BATCH YAML-Command has a mandatory entry:

`    batchFilePath: '/user/me/properties/ScriptWithMultipleYAMLCommands.txt'`

--End of Pg--
