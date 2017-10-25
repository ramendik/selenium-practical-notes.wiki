If twenty years ago we heard of the bandwidths and computing power of today, we would assume that response in common UIs would become instantaneous. Sadly, this did not come to pass, and things in a Web UI normally take time to appear. Because modern AJAX UIs are dynamic, the fact that a page has loaded does not mean all elements are already available.

Delays of a second or less are often not noticed by the user. But even these small delays are important for selenium code because it executed instantly. So by default, when you try to find an element, WebDriver checks the _present_ state of the DOM. And what if the element is not there yet? What if it will appear in a quarter of a second? A `NoSuchElementException` is thrown. Such exceptions can be frustrating.

Other things in UIs might require waiting, too. For example, an entire panel might need to be rendered completely before a certain button becomes responsive. The button itself might be drawn earlier, but not become clickable while the rest of the panel renders.

Several mechanisms for waiting are available in Selenium WebDriver. We describe the mechanisms here; we add more information about using them for some specific cases in [[Art: waiting]].

## Implicit wait

The implicit wait is a WebDriver feature that simply continues to search for an element if one was not found at first. The implicit wait timeout is set to zero by default, disabling this feature.

You can set a different value, for example, 20 seconds. Then, when your code has a `FindElement` call and the element is not found, an exception is not thrown at once. Instead, for 20 seconds WebDriver tries again and again to find the element using the same locator (for example, id, class name, or xpath). If the element is eventually found, execution of the code continues uninterrupted. If the element is not found duting the timeout, a `NoSuchElementException` is finally thrown.

To set the implicit wait timeout in seconds, use the following WebDriver call:

```java
driver.manage().timeouts().implicitlyWait(TimeoutSeconds, TimeUnit.SECONDS);
```

where `driver` is the `WebDriver` object and `TimeOutseconds` is an int value. Use a value of 0 to disable implicit waiting.

## Explicit wait

As opposite to implicit waits, all other waits in the context of Selenium are called "explicit waits".

### Timed wait

The simplest explicit wait is the timed wait. For example, the following code waits one second:

```java
thread.sleep(1000)
```

Note that `thread.sleep()` is defined as throwing `InterruptException`, so you often have to provide a try-catch block to avoid a compilation issue. As timed waits are often required in a Selenium test routine, you might do well to well a universal utility method for a timed wait. The method can also log the wait; this is useful when observing the execution of a test in real time. (When you observe the execution and nothing seems to happen for a time, the "waiting N seconds" logging message provides some certainty).

### WebDriverWait (fluent wait)

WebDriver defines a versatile mechanism for waiting called "fluent wait". 

Under the hood, this mechanism involves creating a condition class, which implements the `ExpectedCondition` interface; the fluent wait polls the condition object every 500 milliseconds. However, usually you do not need to define conditions. The `ExpectedConditions` class provides "canned" common conditions.

WebDriver implements the fluent wait as the `FluentWait` class. But its implementation that is most useful for Web element waits is known as `WebDriverWait`. (By default, a `FluentWait` wait will stop when any exception is thrown; `WebDriverWait` will not stop on `ElementNotFoundException`, which is the required behaviour when waiting for Web elements).

Here is an example that waits for an element with `id="example"` to appear _and become clickable_. The WebElement representing this element is saved. If the event does not happen in 20 seconds, a `TimeoutException` is thrown. 

```java
WebElement exampleElement = (new WebDriverWait(driver, 20)).until(ExpectedConditions.elementToBeClickable(By.id("example")));
```

For a full list of the conditions available in `ExpectedConditions`, see https://seleniumhq.github.io/selenium/docs/api/java/org/openqa/selenium/support/ui/ExpectedConditions.html

### Defining custom conditions

Sometimes the conditions in `ExpectedConditions` are not sufficient. In this case you have to create your own condition classes.

A condition class can implement either `ExpectedCondition<WebElement>` or `ExpectedCondition<Boolean>` . Use `ExpectedCondition<WebElement>` if your wait expects a certain element to appear and the code needs to save the element (as in the example above). Use `ExpectedCondition<Boolean>` if you simply need to wait for an event (for example, if something needs to _dis_appear).

The method that is polled is `apply (WebDriver driver)` . With `ExpectedCondition<WebElement>`, `apply()` returns an element at the end of the wait, **null** if the wait is to continue. With `ExpectedCondition<boolean>`, `apply()` returns **true** at the end of the wait, **false** if the wait is to continue. 

The class also needs a constructor that saves the configuration for the wait (such as a By locator). Another required method is `toString()` that returns a string representation of the wait, used for Selenium logging and for messages in exceptions.

You can review the following sample conditions.

#### Wait for all elements to disappear or become invisible

Selenium does provide `ExpectedConditions.invisibilityOfElementLocated(By locator)` , but there is, as far as Mikhail Ramendik is aware as of 2017, a problem with it. If a new element fitting the locator appears while the wait is ongoing, the wait will not notice it.

For example, if elements A and B match the locator and are visible at the start of the wait, the wait will continue until they are both invisible or disappear. But if, while A and B are still visible, element C appears and also matches the locator, it is not noticed. Then A and B disappear but C stays visible; the wait should continue, but it ends.

You can review a custom condition that constantly checks for new elements matching the locator at https://github.com/ramendik/selenium-practical-notes/blob/master/sample-code/ConditionAllInvisible.java . It implements `ExpectedCondition<boolean>` .

Example of using this condition:

```java
WebElement exampleElement = (new WebDriverWait(driver, 20)).until(new ConditionAllInvisible(By.className("spinner")));
```

This example waits until all elements with class `spinner` disappear or become invisible. If any element like that is still present after 20 seconds, a `TimeoutException` is thrown. 

#### Wait for an element inside a frame to appear and become clickable 

It should be easy with Selenium WebDriver to switch into a frame and then wait for an element to appear and become clickable in it. Switching into a frame is standard and `ExpectedConditions.elementToBeClickable()` is also standard.

However, in an AJAX UI that takes a long time to render, sometimes the frame itself can disappear and reappear during the wait. In some cases, specifically with GeckoDriver, as of 2017 it caused the wait to throw a premature exception.

You can review a custom condition that waits for an element within a frame to become clickable inside a frame. The locators for the element (within the frame) and for the frame (within the main DOM) are provided. Note that upon return WebDriver is switched into the frame. https://github.com/ramendik/selenium-practical-notes/blob/master/sample-code/ConditionClickableInFrame.java . This condition class implements `ExpectedCondition<boolean>` .

Example of using this condition:

```java
WebElement exampleElement = (new WebDriverWait(driver, 20)).until(new ConditionClickableInFrame(By.className("welcome"), By.id("contentframe")));
```

This example waits until an element with class `"welcome"` appears and is clickable within the `frame` or `iframe` element with `id="contentframe"` ; the frame element itself can disappear and reappear without disrupting the wait. If such an element is not present after 20 seconds, a `TimeoutException` is thrown. 

## Implicit and explicit waits in the same code

Obviously, WebDriverWait can achieve much more diverse kinds of waiting than the use of implicit wait timeouts. Implicit waits works only when searching for an element. It does not allow waiting for an element to become visible, to disappear, and so on.

However, implicit waits are a very convenient solution for a very common problem - UIs that can take a small time to render. Any AJAX UI can turn out to be like that, and as small delays are very hard to notice when using the UI manually, one often discovers the problem only after seeing exceptions in Selenium code. If one sets an implicit wait timeout, the laggy UI is handled transparently.

Unfortunately, when an implicit wait timeout is set, explicit fluent waits (WebDriverWait) can become too long. This normally manifests when the WebDrivrWait call waits for some element to disappear. When the element does disappear, the implicit wait causes WebDriver to keep searching for it for some time. Therefore, the explicit wait finishes later than it should.

The handy saying is "do not mix explicit and implicit waits". 

Some sources say that, to avoid this problem, it is best not to use implicit waits at all. The viewpoint is explained on the following pages:

* https://sqa.stackexchange.com/questions/12583/is-it-a-bad-practice-to-use-implicit-wait-in-selenium-webdriver-should-one-use
* https://stackoverflow.com/questions/10404160/when-to-use-explicit-wait-vs-implicit-wait-in-selenium-webdriver/28067495#28067495 (while the question is about Python, the answer applies equally to Java)

Unfortunately, in a typical laggy AJAX UI, not using implicit waits can make development significantly more complicated. A need to wait a split second can exist at every element search. So one would need to replace every single call to `findElement()` with a call to an explicit wait. Moreover, consider the following typical way of finding an element:

```java
WebElement containerElement = driver.findElement(By.id("container"));
WebElement buttonElement = containerElement.findElement(By.className("button"));
```

In this search, we first find the container, and then the button element within the container. There might be more elements with class `"button"` elsewhere on the page, but we need the one inside the container, so we need to find the container first.

But in a laggy UI, the button element might take a second to render even when the container is already available.

With implicit waits, the code will work normally. But there is no easy way to make it work correctly without implicit waits, because all ExpectedConditions search for elements directly from the driver. We would have to develop a custom condition or to replace the two searches with a single complicated XPath search.

Therefore, in the opinion of this author (Mikhail Ramendik), implicit waits are, or better or worse, an essential tool. And yet they interfere with explicit waits (WebDriverWait).

The suggested solution is to disable implicit waiting (set the timeout to 0), execute the explicit wait, then set the implicit wait timeout again. For predictable code behaviour, it is important to set the timeout in any event, even if the explicit wait throws an exception. A **try ... finally** block is useful for the purpose. 

To avoid littering your code with implicit wait setting and **try ... finally** blocks, you can use the following utility method:

```java
	public static void waitFor(ExpectedCondition<?> condition,int timeoutSeconds) throws Exception {
	    setImplicitWait(0);
	    try {
	        (new WebDriverWait(driver, timeoutSeconds)).until(condition);
	    } finally {
	        setImplicitWait(WAIT_REGULAR);
	    }
	}
```

here, `WAIT_REGULAR` is the constant defining the regular implicit wait timeout in your application (for example, 20 seconds). 

Now, to wait for any condition, just call `waitFor(condition,timeout)` . Unfortunately, with this method, if the condition returns a WebElement, you will not be able to use the value and will have to find the element again. But you can implement a separate method for these cases:

```java
	public static WebElement waitForWithReturn(ExpectedCondition<WebElement> condition,int timeoutSeconds) throws Exception {
	    setImplicitWait(0);
            WebElement result = null;
	    try {
	        result = (new WebDriverWait(driver, timeoutSeconds)).until(condition);
	    } finally {
	        setImplicitWait(WAIT_REGULAR);
	    }
            return result;
	}
```

Next: [[Art: introduction]]