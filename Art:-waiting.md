Waits are a very common need when developing Selenium tests. because code execution is near-instantaneous and UIs often lag. Even if one can not see a lag of under a second when using a UI manually, it might very well be enough to matter for automated code. At other times, the lag is quite noticeable, and while UI developers probably _should_ see annoying lags as high-priority defects, this is not always the case.

The technical side of the types of waiting available in Selenium is described in [[Tech: waits]]. Here we cover some considerations for specific cases.

## Timed wait for strange problems

The timed wait, `thread.sleep(seconds*1000)`, is always the simplest to implement. And for short waits, it often suffices. 

If something is going wrong, for example, a `sendKeys()` call for an input field does not always get the correct data into the field, adding a wait of 2 or 3 seconds often fixes the issue. (Sometimes you need to add the wait _after_ the call to `sendKeys()` and at other times _before_ it, so it is best to try both options when resolving a problem).

The weirder the issue, the more likely it is to be resolved by adding a small wait. In one case, fields that were normally selected by default in an entry form were mysteriously not selected when the form was filled by Selenium code. A wait of 3 seconds before clicking the Next button has fixed the issue.

However, while a small timed wait is often good, a _large_ one is most likely a bad idea. If there is some form or field that can take 10 seconds to load, it can one day take 20 seconds and ruin the test routine. On the other hand, if one makes the test routine wait 20 seconds but most of the time a field rales 10 seconds to render, time is being wasted, and automated testing routines are often too time-consuming already.

I would suggest a rule of thumb that in 95% of cases, the maximum permissible timed wait is 5 seconds. If that is not enough, seek some more "smart" way to wait, such as waiting for an element to appear or disappear.

## Waiting for "Loading" to finish

If there is a long UI delay, the UI often provides a "Loading" indicator, such as a spinner (or many spinners). Obviously, automated testing code should wait for the indicator(s) to disappear. 

It can often be tricky to find out the identifiers (such as id or, more commonly, class) of the "Loading" elements. By the time you can right-click the element, open the Inspect window, and read the HTML, loading can finish.

The simplest way around the issue is by asking the UI developers. They can normally tell what class name, id, and so on the spinners or other loading indicators use. If the search for the identifier they gave fails, check if frames/iframes might be present; if they are, you need to switch WebDriver into the correct frame - or, if the indicator is outside a frame, switch it out of frames to the "default content". See [[Tech: frames (and finding them)]]

If you can not get the information from UI developers, you can always log the `outerHTML` attribute of any element. You can find the body element to get the DOM content for the entire page:

```java
System.out.println(driver.findElement(by.tagName("body")).getAttribute("outerHTML"));
```

If the log was output at the time when the indicator was visible but you can't find the indicator in the HTML code, again you need to check if frames are the issue. You might need to switch WebDriver into a frame or out of a frame.

When you know how spinners are identified, you can wait for all of them to become invisible or disappear. You can use `ExpectedConditions.invisibilityOfElementLocated(By locator)` but it appears that in some cases (when some spinners appear after others) it might end too early. For more information, and for a solution, see [[Tech: waits]] (Defining custom conditions).

It can be a good idea to add a small timed wait after waiting for the loading indicators to disappear (one second normally works). Something in the UI might not have rendered just in time.

## Waiting for loading without an indicator

Sometimes, a UI can take time to load and no "loading indicator" is available. 

If the time is only a few seconds, implicit waiting (if you are using it) can suffice for this case. However, the loading can take much longer. Moreover, before the loading ends, some elements might be available, but show wrong data or not work when clicked.

In such a case, it is best to work out an element in the UI that is displayed only when the page has fully loaded. This might be an element that your test suite does not even interact with. It just has to appear among the last "batch" of rendered objects. 

It is usually possible to observe the loading process carefully and note which parts of the UI take the longest time to appear. Then, when the loading is over, use Inspect on these parts of the UI and determine how ti find the leement. 

When the element is found, use `ExpectedConditions.elementToBeClickable()` to wait for it in the code. For details, see [[Tech: waits]].

(No Next link is available because this is the last page of the sequence at the moment)