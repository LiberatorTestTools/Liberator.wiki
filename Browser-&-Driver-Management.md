## Close/Quit Driver #

Quitting the driver uses the built in Selenium Quit method, but also kills the underlying driver processes.

    driver.ClosePagesAndQuitDriver();

## Retrieving Logs and Log Types #

Chrome, Opera and PhantomJS expose some of their logs to third party applications. The Selenium drivers for Chrome and Opera also expose a log, whilst PhantomJS stores a web interaction log in HTTP Archive format (HAR).

    driver.GetAvailableLogTypes();

* Chrome will return two values: browser, driver
* Opera will return two values: browser, driver
* PhantomJS will return two values: har, browser

The log entries for a log type are retrieved with:

    driver.GetAvailableLogEntries("browser");

## Setting Timeouts #

Selenium contains three timeout properties that are settable through RatDriver - ImplicitWait, AsynchronousJavaScript and PageLoad.

    driver.SetImplicitWait(0, 10, 0);
    driver.SetPageLoadTimeout(0, 30, 0);
    driver.SetScriptTimeout(0, 10, 0);

## Window Size & Position #

Where available to the underlying driver, the size of the currently selected browser window can be easily retrieved as a tuple. This is in the format Tuple<int, int> where the two digits refers to the width and height of the window.

    Tuple<int, int> size = driver.GetWindowSize();

Getting the position of the browser window also returns a tuple, only the values are for the x and y coordinates rather than width and height.

    Tuple<int, int> size = driver.GetWindowPosition();

Setting the size of a window is similarly easy:

    int width = 640;
    int height = 480;
    driver.ResizeBrowserWindow(width, height);

Although Chrome does not appear to return a window size, although it does appear to allow us to set one. There is also an oddity with Edge in that it returns seemingly inaccurate values for its window size:

    ratDriver.ResizeBrowserWindow(640, 480);
    Tuple<int, int> size = ratDriver.GetWindowSize();
    Assert.IsTrue(size.Item1 == 639);
    Assert.IsTrue(size.Item2 == 479);

## Getting Page Source #

As with Selenium, we can fetch the source html for a page with a single statement. 

    string source = ratDriver.GetPageSource();

We can also check the source for a text string and return true if it is found:

    bool found = ratDriver.CheckPageSourceForText("Developments");