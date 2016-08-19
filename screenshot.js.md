```javascript
var b = pizza.open("www.google.com");
var screenshot = b.screenshot();
var file = new java.io.FileOutputStream("google.png");
try {
  file.write(screenshot.bytes);
} finally {
  file.close();
}
```