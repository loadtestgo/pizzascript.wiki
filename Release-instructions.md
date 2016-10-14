### Bump release version

Update the gradle.properties file using the gradle task:

````gradle incVersion````

### Build & Test

````
gradle clean
gradle dist:distZip -Prelease
unzip dist/build/distributions/pizzascript-x.x.x.zip
pizzascript-x.x.x/bin/pizzascript-ide
````

Verify that the editor loads and that basic functionality works.

Run the tests in the script-tester directory.

Check that in!

### Create new release in github

[New Release](https://github.com/loadtestgo/pizzascript/releases/new)

Set the tag to: `vX.X.X`

Set the version to: `X.X.X`

Add summary of new fixes/enhancements.

Attach the zip package built & tested earlier:

`dist/build/distributions/pizzascript-x.x.x.zip`

### Update links

The following contain links to the distribution that need to manually updated:

* The main [README.md](https://raw.githubusercontent.com/loadtestgo/pizzascript/HEAD/README.md)
* The pizzascript.org [index.html](https://raw.githubusercontent.com/loadtestgo/pizzascript/HEAD/docs/index.html)
