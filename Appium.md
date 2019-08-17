
Appium is an http server written in Node.js that creates and handles WebDriver sessions.


# appium architecture
 * IOS - Apple UIAutomation API in javascript 
 * Android - selendroid 


   test script => appium server => IOS uiautomator/ android selendroid => bootstrap.js/jar

# JSON WP- JavaScript Notation wire protocol
a specific set of predefined standardized endpoints exposed via a RESTful API.

webdriver + installing./uninstalling apps

endpoints of the API
* /session/:sessionId
* /session/:sessionId/element
* /session/:sessionId/elements
* /session/:sessionId/element/:id/click
* /session/:sessionId/source
* /session/:sessionId/url
* /session/:sessionId/timeouts/implicit_wait

AppiumDriver.getPageSource();  => /session/:sessionId/source  => get web page source or XML representation of the UI hierarchy



# Appium session

# desired Capabilities

# the Appium server and the client library