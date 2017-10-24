XPath is a powerful query language for XML. You can, in theory, find any node in any XML document, starting from the top or from any other node, using XPath.

There are several versions of the XPath specification out there. You can be sure that XPath version 1 is supported. Anything else depends on the relationship between WebDriver and the particular browser, as WebDriver relies on browser support for XPath. According to http://acdcjunior.github.io/xpath-2-3-version-selenium-webdriver-support.html , in most cases WebDriver supports version 1.0 only.

A full specification for XPath 1.0 is available at https://www.w3.org/TR/1999/REC-xpath-19991116/ . However, it can be pretty overwhelming. Moreover, with XPath, it is very easy to create expressions that are quite arcane and hard to decipher for those maintaining the code in the future. Also, some features of XPath can lead to a "brittle" element search that can fail because of any very minor UI code change. Finally, XPath implementation in a browser can be really slow (especially in Internet Explorer).

There are browser plugins that create XPath expressions for finding any given element. Unfortunately, these expressions are usually of the arcane and brittle kind.

Here, I describe a limited way of using XPath for finding elements. While it does not cover all capabilities of XPath, it is easy to master and the resulting code is relatively easy to maintain.

## Limited XPath syntax

In this limited approach, an XPath expression consists of the initial path, the tag name, and the selection criteria. For example, in this XPath expression:

```xpath
//div[contains(@class,'gridxRow') and normalize-space(.)='test row text']
```
`//` is the initial path, `div` is the tag name and everything inside the square brackets `[...]` is the selection criteria.

### Initial path

The initial path shows where the system should search for the element. `//` means searching for the element in the entire DOM. If you are searching from the WebDriver object (`driver.findElement(By.xpath("..."))`), your XPath expression should usually start with `//`.

**Important:** if you are searching from a WebElement object (`someElement.findElement(By.xpath("..."))`), the search will still include the entire DOM, not just the element under this element. So to limit your search to an element, use different initial paths:

* `.//` means searching for the element everywhere under the current element
* `./` means searching for the element _immediately_ under the current element. That is, only the immediate child elements, not their child elements, are searched. Absence of an initial path produces the same effect but is less verbose.
* `../` means elements immediately under the _parent_ of this element. You can also use `..//` for all elements subordinate to the parent, `../../` for elements under the "grandparent", and so on. Things can quickly become unmanageable, though. 
* `./ancestor::` searches all elements that are ancestors of this element (and no other elements). This can be quite useful sometimes.

An XPath expression can consist of only the path. This is useful, for example, to find the immediate parent: 

```java
WebElement parentOfElement = someElement.findElement(By.xpath(".."))
```

### Tag name

The tag name is, of course, the name of the HTML tag in the element. If the tag name is not known, you can replace it with `*` to search for all elements that match the criteria. However, using `*` can make the search much slower. So if you know the tag name of the element you are looking for, put it in the XPath expression.

The XPath expression can consist of an initial path and a tag name only, or even just a tag name. This can be useful if you want to find an element by its tag name and the element must be an immediate child of an element you have already found. For example, you can find all `<div>` elements immediately under a certain element:

```java
List<WebElement> divsUnderElement = someElement.findElements(By.xpath("div"));
```

Unfortunately, the tag name part fails to work if the actual tag name is a part of a _local namespace_. Usually, you can encounter local namespaces if you process tags within an `<svg>` tag (such as `<g>`). If you search for `.//g` using XPath, the search will not find the element. The simplest workaround is to use `*` as the tag name part and `local-name()='g'` in the selection criteria.

### Selection criteria

Selection criteria are the "fun part" of the limited XPath subset described here. They are placed in square brackets after the tag name. The system searches for an element that matches the criteria. You can use the following syntax elements in the criteria:

* Numbers
* Strings in single quotes `'example'`. While double quotes `"example"` are supported as well, double quotes are already string denominators in your Java code, so you would have to escape them. Using single quotes is more convenient.
* Comparison operators: `=` for strings and numbers (**important: = not ==**), `<` and `>` for numbers
* Logical operators: `and`, `or`, `not`
* `@attribute` which returns the value of any attribute. For example, `@widget-id` returns the value of the attribute `widget-id` (if the element has an attribute of this name). With this feature, you can use XPath to search by _any_ attribute without looping through elements.
* `contains(a,b)` which is true if string a contains substring b
* `normalize-space(.)` which returns the text information under the element and under any subordinate elements, joined (similar to `getText()`). While `.` is the element, in the context of string comparisons it is converted to a string; however, there can be line breaks instead of spaces and other stray whitespace, which is normally filtered out by HTML processing. `normalize-space(.)` returns the text in the form you normally work with.
* `text()` which returns the text information under the element _excluding_ subordinate elements. Use this function to find the element that immediately contains the text. For example, with `<a><b>mytext</b></a>`, the xpath criterion `text()='mytext'` applies to `<b>` but not `<a>`. But `normalize-space(.)='mytext'` applies to `<b>` and to `<a>`. 
* `local-name()` which returns the tag name, ignoring any namespace issues.

## XPath selection examples 

Finding the title bar on a page. The title bar has `titlebar main` in the class, but there are other elements with just `titlebar` or just `main`, so one has to search for these two together, divided by a space.

```java
WebElement titlebar = driver.findElement(By.xpath("//div[contains(@class,'titlebar main')]"));
```

Finding a button in a button bar. While the button bar has an id, the buttons within it have to be distinguished using the `aria-label` attribute. So the code uses XPath to access that attribute.

```java
WebElement bmBarItems = driver.findElement(By.id("bm-bar-items"));
WebElement backButton = bmBarItems.findElement(By.xpath("//span[contains(@aria-label,'Back')]"));
```

Finding a menu item by its text. The drop down menu list is already selected, but we need to find the element that contains the text of the required item. `itemName` is a string containing the item text.

WebElement menuItem = dropdownMenuList.findElement(By.xpath(".//*[text()='" + itemName + "']"));
```

Find all nodes of a list that have the predefined text (which is in the `text` String variable). The parent element containing the list itself is already found; nodes of this list have `gridxCellContent` in their class.

```java
List<WebElement> nodes = list.findElements(By.xpath(".//div[contains(@class,'gridxCellContent') and normalize-space(.)='" + text + "']"));
```


## Child element as a part of selection criteria

As mentioned above, the full feature set of XPath is much bigger; the use of advanced features can make an XPath query arcane, hard to read, to debug, and to maintain.

However, there is one particular feature that is, while more complicated than the limited set described above, often useful. You can add a child element to the selection criteria when searching for an element.

In this case, a full element selection expression (initial path, name, criteria) becomes a part of the criteria. This is far easier to explain by example:

```xpath
//div[contains(@class,'container') and .//span[contains(@class,'button')]]
```

This XPath expression selects all `<div>` elements in the page that:

* Have `container` in their class and
* have at least one `<span>` child element that has `button` in its class

For a sample element search that uses this feature, see [[Art: Example of a tricky search]]

## Debugging an XPath selection

As XPath is a complicated language and the Java IDE provides no highlighting or other aid for XPath expressions, errors in XPath are common. The typical manifestation is an exception when trying to search for an element using XPath; if using `findElements()`, an empty list might be returned instead of an exception. There are a few ways to debug XPath element selection.

* Log and review the message that the expression displays. If an XPath expression is invalid (for example, some brackets were mixed up), the expression usually notes this fact.

* Use online XPath validation sites like https://www.freeformatter.com/xpath-tester.html

* Simplify the expression temporarily (but save the original expression, for example, by making a copy and commenting it out). For example, if `.//div[@a='b' and @b=0]` finds nothing and should find the required element, try `.//div[@a='b']`; if that still fails, try `.//div`. If at some point elements are found, log their `getAttribute('outerHTML')` to check if the required element is among them. If it is, then the search criterion you have just removed is the problem. 

* If you have removed all the selection criteria, the XPath expression now just has the path and tag name (`.//div`), and the selection still finds nothing, it is likely that the tag name is a part of a local namespace. Try `.//*[local-name()='div']` instead; if it works, add `and` with the other criteria.

* If you can not formulate a complete working criterion because it fails for an unknown reason, simply use `findElements()` to select several elements including the required element, then loop through them to find the correct one. You can also use websites like StackOverflow to ask why your XPath expression does not work, but be sure to provide the full expression and the relevant snippets from the HTML page.

Next: [[Art: Example of a tricky search]]