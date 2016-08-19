Save the following to ```foo.js```

```javascript
a = "hello there,";
doStuff = function() {
    console.log("stuff is now being done");
}
```

Then the following script will read and execute this file inline:

```javascript
load("foo.js");

console.log(a);
doStuff();
```

`foo.js` is loaded from the current working directory.

The output is:

```
hello there,
stuff is now being done
```
