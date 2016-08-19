### Bump release version

Update the gradle.properties file using the gradle task:

````gradle incVersion````

### Build & Test

````
gradle distZip
unzip script-editor/build/distributions/script-editor-x.x.x.zip
script-editor-x.x.x/bin/script-editor
````

Verify that the editor loads and that basic functionality works.

Run the tests in the script-tester directory.

### Create new release in github

[New Release](https://github.com/loadtestgo/pizzascript/releases/new)

Set the tag to: `vX.X.X`

Set the version to: `X.X.X`

Add summary of new fixes/enhancements.

Attach the file built & tested earlier:

`script-editor/build/distributions/script-editor-x.x.x.zip`

### Update links

The following contain links need to manually updated:

* (README.md)[]
* (index.html)[]

