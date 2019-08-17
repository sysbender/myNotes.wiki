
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

client request the server to create a session (ID) to identify the application under testing


# desired Capabilities

* automationName - the automation engine, Selendroid, Appium
* platformName - OS platform
* platformVersion - OS version
* deviceName - the type of mobile device or emulator to use
* app - path or url of app
* browserName - Safari, Chrome
* newCommandTimeout - 60 , the time to wait for server to end the session before assuming the client quit
* autoLaunch - install and launch the app automatically
* language - for simulator/emulator
* locale -
* udid -  aunique device identifier ot identify iOS device , 40 chars
* orientation - start in a certain orientation in simulator/emulator
* autoWebview - false , hybrid app and move directly into the webview context
* noReset - false , reset the app's state before the session starts
* fullReset - false , delete the entire simulator folder

## for android:
## for iOS capabilities


# the Appium server and the client library

the Appium server is used to interact with different platforms.

Appium extends the WebDriver client libraries that support Appium extensions to the WebDriver protocol.
such as multitouch gestures, screen orientation.

