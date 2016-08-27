[loadtestgo.com](https://loadtestgo.com)

```javascript
var b = pizza.open();

// Open the main page
b.open("loadtestgo.com");

// Click the login button (button containing the text 'Login'
b.click("button:contains(Login)");

// Wait for the navigation to the login page to complete
b.waitPageLoad();

// Input user name and password
b.type("#inputUsername", "demo@loadtestgo.com");
b.type("#inputPassword", "password");

// Click the second button on the page containing the text 'Login'
// Note that :nth is 0 based, so 1 is the second item
b.click("button:contains(Login):nth(1)");

// Wait for the login to complete
// This waits for the POST & the POST redirect to complete,
// redirects are automatically waited on by Browser.waitPageLoad()
b.waitPageLoad();
```

[demo.nopcommerce.com](http://demo.nopcommerce.com)

```javascript
// Note this script will fail unless you register a user with the
// username and password below.  Every day the registered users
// are cleared out.

// Open the main page
var b = pizza.open("http://demo.nopcommerce.com/");

// Click on the login page button and wait for it to load
b.click("a.ico-login");
b.waitPageLoad();

// Enter the login details
b.type("#Email", "mark@loadtestgo.com");
b.type("#Password", "pizzascript");

// Click the login button, and wait for the login to complete
b.click("input.login-button");
b.waitPageLoad();
```