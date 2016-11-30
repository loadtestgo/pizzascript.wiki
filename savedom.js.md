```javascript
var b = pizza.open("www.google.com");

// Get the current DOM for the main frame
var s = b.getOuterHTML();

// Save off the results
pizza.saveFile("dom.html", s);
```