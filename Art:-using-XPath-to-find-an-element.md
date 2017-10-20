XPath is a powerful query language for XML. You can, in theory, find any node in any XML document using XPath.

There are several versions of the XPath specification out there. You can be sure that XPath version 1 is supported. Anything else depends on the relationship between WebDriver and the particular browser, as WebDriver relies on browser support for XPath. According to http://acdcjunior.github.io/xpath-2-3-version-selenium-webdriver-support.html , in most cases WebDriver supports version 1.0 only.

A full specification for XPath 1.0 is available at https://www.w3.org/TR/1999/REC-xpath-19991116/ . However, it can be pretty overwhelming. Moreover, with XPath, it is very easy to create expressions that are quite arcane and hard to decipher for those maintaining the code in the future. Also, some features of XPath can lead to a "brittle" element search that can fail because of any very minor UI code change. Finally, XPath implementation in a browser can be really slow (especially in Internet Explorer).

There are broswer plugins that create XPath expressions for finding any given element. Unfortunately, these expressions are usually of the arcane and brittle kind.

Here, I describe a limited way of using XPath for finding elements. While it does not cover all capabilities of XPath, it is easy to master and the resulting code is relatively easy to maintain.

## Limited XPath syntax

In this limited approach, an XPath expression consists of the initial path, the tag name, and the selection criteria. For example, in this XPath expression:

```xpath
//div[contains(@class,'gridxRow') and .//td[@colid='msname' and normalize-space(.)='test row text']]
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
webElement parentOfElement = someElement.findElement(By.xpath(".."))
```

### Tag name

The tag name is, of course, the name of the HTML tag in the element. 