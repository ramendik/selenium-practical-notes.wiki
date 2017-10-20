In Java, a WebDriver object represents Selenium WebDriver. This object is linked to a browser session. Creating and initializing this object also starts the browser and establishes a connection between the application and the browser.

To create the WebDriver object, you first need to ensure that `org.seleniumhq.selenium` libraries are included in your project. With a Maven project, you simply include them as a dependency:

```xml
    <dependency>
    	<groupId>org.seleniumhq.selenium</groupId>
    	<artifactId>selenium-java</artifactId>
    	<version>3.6.0</version>
    </dependency>
``` 

**Note:** check the latest version of Selenium at http://www.seleniumhq.org/download/ . This documentation was written for Selenium 3.x.

The procedure for creating and initializing a WebDriver object depends on the browser. There are particular WebDriver classes for browser drivers, such as `ChromeDriver` or `FirefoxDriver`. However, outside of the part creating the object, your code shoiuld always use the generic WebDriver type in order to work with different browsers as necessary. It is generally advisable to keep the creation and management of the driver object in a separate helper class, sometimes called `DriverManager`.

The details of creating the driver object for various browsers can be found online in the documentation for the browser drivers. Here we shall simply provide sample code for creating a driver object for Chrome or Firefox depending on a previous setting.
```java
		if (browser == BrowserType.CHROME) {
			System.setProperty("webdriver.chrome.driver", driverPath + "chromedriver.exe");
			ChromeOptions chOption = new ChromeOptions();
			chOption.addArguments("--disable-extensions");
			chOption.addArguments("test-type");
			chOption.addArguments("disable-infobars");
			Map<String, Object> prefs = new HashMap<String, Object>();
			prefs.put("credentials_enable_service", false);
			prefs.put("profile.password_manager_enabled", false);
			chOption.setExperimentalOption("prefs", prefs);
			if ( ! "".equals(browserLocation) ) {
				chOption.setBinary(browserLocation);
			}
			driver = new ChromeDriver(chOption);
		}
		if (browser == BrowserType.FIREFOX) {
			System.setProperty("webdriver.gecko.driver", driverPath + "geckodriver.exe");
			DesiredCapabilities capabilities = DesiredCapabilities.firefox();
			capabilities.setCapability("acceptInsecureCerts", true);
			FirefoxOptions ffOption = new FirefoxOptions();
			ffOption.addCapabilities(capabilities);
			if ( ! "".equals(browserLocation) ) {
				ffOption.setBinary(browserLocation);
			}
			driver = new FirefoxDriver(ffOption);
		}
```

Notice the `System.setProperty` calls where the code sets the location for binary driver files. Each browser driver for Selenium provides a separate driver binary file that handles immediate interaction with the browser. These driver binaries are available for download from Selenium driver pages, listed here http://www.seleniumhq.org/download/ under "Third Party Drivers".

When you create the driver object, a browser window opens. To interact with a UI, we need to load its initial page into the browser. And before loading the page, we need to ensure the driver waits enough time for the page to load. The following code sets the page load timeout to 300 seconds (5 minutes) and loads the Google page (as an example):

```java
driver.manage().timeouts().pageLoadTimeout(300, TimeUnit.SECONDS);
driver.get("http://www.google.com");
```

Next: [[Tech: finding Web elements]]