XPath is a powerful query language for XML. You can, in theory, find any node in any XML document using XPath.

There are several versions of the XPath specification out there. You can be sure that XPath version 1 is supported. Anything else depends on the relationship between WebDriver and the particular browser, as WebDriver relies on browser support for XPath. According to http://acdcjunior.github.io/xpath-2-3-version-selenium-webdriver-support.html , in most cases WebDriver supports version 1.0 only.

A full specification for XPath 1.0 is available at https://www.w3.org/TR/1999/REC-xpath-19991116/ . However, it can be pretty overwhelming. Moreover, with XPath, it is very easy to create expressions that are quite arcane and hard to decipher for those maintaining the code in the future. Also, some features of XPath can lead to a "brittle" element search that can fail because of any very minor UI code change.

There are broswer plugins that create XPath expressions for finding any given element. Unfortunately, these expressions are usually of the arcane and brittle kind.

Here, I describe a limited way of using XPath for finding elements. While it does not cover all capabilities of XPath, it is easy to master and the resulting code is relatively easy to maintain.

In this limited approach, an XPath expression consists of the initial path, the tag name, and the selection criteria. For example, in this XPath expression:

```xpath
//div[contains(@class,'gridxRow') and .//td[@colid='msname' and normalize-space(.)='test row text']]
```
`//` is the initial path, `div` is the tag name and everything inside the square brackets `[...]` is the selection criteria.