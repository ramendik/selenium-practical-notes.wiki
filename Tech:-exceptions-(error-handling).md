Selenium WebDriver is a proper Java library. So when something is not going according to plan, it does what a proper Java library is expected to do: throws exceptions.

All WebDriver exceptions are descendants of `WebDriverException`. So if you want to intercept any exceptions coming from WebDriver, you can catch `WebDriverException`. For example:

```java
try {
    WebElement myButton = driver.findElement(By.id("myButton"));
    myButton.click();
} catch (WebDriverException wde) {
    logger.info("Something went wrong when trying to click myButton");
}
```

With this code, any WebDriver-related error will lead to the same log message. For example, the element might not exist, or might be covered by another element, or might not be clickable, and so on.

WebDriver has many exceptions that correspond to different problems. The message that accompanies the exception is usually quite verbose, so you can have an idea of what is going on if you log the exception itself. Some very common exceptions are:

* `NoSuchElementException` : a call to `findElement()` failed to find any element that matches the locator. (Note: `findElements()` does not throw this exception, instead, it returns an empty list in this case).
* `StaleElementReferenceException` : a WebElement is pointing to an element that is not in the DOM. This means that since the code found the element the DOM has changed (and therefore the page content has changed, whether or not the change is visible to the user).  

You can do a lot with WebDriver exceptions if you understand Java exception handling in general. If you are not sure that you understand it, it would be best to learn it. The following guides describe Java exception handling as applied to Selenium, with good examples:

* https://huddle.eurostarsoftwaretesting.com/exceptions-in-selenium-webdriver/
* http://toolsqa.com/selenium-webdriver/exception-handling-selenium-webdriver/