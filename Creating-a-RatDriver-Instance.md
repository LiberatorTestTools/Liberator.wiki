## Creating a Generic Instance #

RatDriver uses generics, which for those of you with less experience means that a single class can be used to define and create a whole range of associated objects. For those using the framework, the only evidence of this happening will be on the creation of a RatDriver instance.

For a ChromeDriver instance, this would be:

    var chromeDriver = new RatDriver<ChromeDriver>();

Similarly, a FirefoxDriver instance would require:

    var firefoxDriver = new RatDriver<FirefoxDriver>();

The browser drivers currently available are:

* ChromeDriver
* EdgeDriver
* FirefoxDriver
* InternetExplorerDriver
* OperaDriver
* PhantomJSDriver

Intended for v1.0 are the following:

* AppiumDriver
* HTMLUnit



## Loading a Firefox Profile #

An instance of Firefox can be launched with a preset profile, which has been loaded into the local machine's Firefox Profile Manager by using the name of the profile. Using the name "Automation" for this profile would require the following:

    var firefoxDriver = new RatDriver<FirefoxDriver>("Automation");

A profile can also be loaded from a directory on disk, with two parameters (a) the location of the profile and (b) whether to clean the source directory. For example:

    var firefoxDriver = new RatDriver<FirefoxDriver>("C:\Automation\Profile", true);



## Chrome Mobile Emulation #

It is also possible to leverage the mobile emulation tools within Chrome. These resize the viewing window and emulate the screen size of the device specified. Touch Actions are intended for a later update, due to the experimental nature of the functionality in the underlying driver, but for now all desktop actions will work as without emulation.

For an iPhone 6S+, the following code would be used:

    var chromeDriver = new RatDriver<ChromeDriver>(EnumPhoneType.AppleiPhone6Plus, true);

Sadly, the full list of emulations made available by Chrome is difficult to find. We have verified that the following list of device names are currently emulated:

* Amazon Kindle Fire HDX
* Apple iPhone 6 Plus
* Apple iPhone 6
* Apple iPhone 5
* Apple iPhone 4
* Apple iPad
* Apple iPad Mini
* BlackBerry PlayBook
* BlackBerry Z30
* Google Nexus 10
* Google Nexus 7
* Google Nexus 6
* Google Nexus 5
* Google Nexus 4
* LG Optimus L70
* Nokia Lumia 520
* Nokia N9
* Samsung Galaxy S III
* Samsung Galaxy Note 3
* Samsung Galaxy Note II

As we verify more, we will amend this list.