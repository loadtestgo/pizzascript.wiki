**Q: How does this project differ from Selenium / WebDriver?**

A: The main thing is PizzaScript captures page load performance metrics and can modify/examine HTTP
requests during the test.  You could use a proxy with Selenium to do this, but doing so can cause 
subtle changes to how requests are made (e.g. packet timings, http concurrency, http headers, http
version, SSL protocol).

Other differences include:

- The PizzaScript API is simple and use case driven.  We want you to be able write tests
  without the API getting in your way.  We're not trying to make the API overly Object
  Orientated, or limiting what you can automate to what a real user would do.
- It works with modern dynamic apps without requiring complex wait logic and retry
  wrapper functions.
- You can trigger script failures on HTTP status codes.
- The source code is much much smaller and much more understandable.
- Element visibility errors are more detailed, making certain failures easier to debug.
- There's a built-in IDE for debugging and running scripts.

There are things Selenium does better though, not least of which is its compressive
browser support.  If you want to run scripts on a wide range of browser Selenium based
testing is a better choice.

**Q: Is there a script recorder?**

A: There's an IDE for writing and debugging scripts. CSS selectors can be generated
for HTML elements by clicking on them.  This makes it very efficient to write scripts
once you have a basic understanding of the API.

**Q: What browsers are supported?**

A: Currently only Chrome is supported.