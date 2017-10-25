This wiki contains a brief tutorial for Selenium and notes on certain practical ways of using it. It is intended to help one "ramp up" for AJAX UI testing automation as quickly as possible. It presents only the information that is necessary for a practical start and aims to take as little of your time as possible. 

Information is necessarily condensed. Links for more detailed information are provided; if you want to "drill down" into any particular area, follow these links and also use other Internet sources. 

While a number of Selenium WebDrver tutorials exist, the ones I (Mikhail Ramendik) have seen concentrate on simple cases. This document attempts to cover practical testing of AJAX UIs. It is written from the viewpoint that "manual" development is preferable to automated "macro recording"; I understand this can be controversial, and this is merely a practical guideline from my perspective, not a debating document. 

The document is a reflection of the experience that I have gathered over a year of using Selenium WebDriver in IBM testing (Application performance Management and BlueMix Application Monitoring). To use this document fully, you must be able to understand the basics of Java and to build and run a Java application. (Selenium is available for other languages including Python but this document uses Java syntax). You also need some understanding of XML.

The required tools are Google Chrome, v8 JVM, and Notepad++. A Java IDE is preferrable (for example, Eclipse). Setting them up is not covered. Setting up a Selenium build is covered very briefly.

You can read this wiki sequentially as a tutorial. Start at [[Concept: introduction]] and follow "Next" links.

For tables of contents, see the pages of the sections:

[[Concept: introduction]]

[[Tech: introduction]]

[[Art: introduction]]

Feedback is welcome to mr@ramendik.ru ; you can also use the issue tracking system for this GitHub project.

The following license applies to the entire content of this wiki, with documentation being a kind of software:

Copyright (c) 2017 Mikhail Ramendik, with permission from IBM

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in
all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN
THE SOFTWARE.

