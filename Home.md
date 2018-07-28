Welcome to RatDriver, which is an additional abstraction layer that sits on top of Selenium and handles the underlying WebDriver code in a way that simplifies the coding required for testers to automate their tests. RatDriver places the focus back on knowing what the WebDriver should be doing during automated tests by removing the need to be an expert at Selenium. The standard pitfalls of automated testing, such as slow page loads and race conditions, are covered by the internal workings of RatDriver.

## Why? #

Good question! ... why code an abstraction layer for what Dev-In-Test automators have been doing for years? Why "reinvent the wheel" as some may say?

Simply put, more companies need automation than the available supply of testers with intermediate to advanced C# knowledge. It has become harder and harder for companies to hire automators with the correct understanding of the DOM who also understand the correct methodologies for quality software testing. No offence meant to developers, but their mindset is NOT the same as that of a tester and they generally will not cover the gamut of test cases that a UAT team requires. The solution is to make the act of writing automated tests simpler, allowing less experienced testers to write better and more powerful tests.

Our MD here at Totally Ratted Developments has made a career of creating and revamping test frameworks for companies on both the FTSE100 and NASDAQ indexes. Most working frameworks have specific things in common and so we have brought these things together into what we are releasing here as RatDriver.

## What are the benefits? #

1. Few of us have a real handle on the number of options available to Selenium when running the individual drivers. The vast majority of automation frameworks only utilise these options when they are solutions to particular problems.

    RatDriver exposes the settings for each of the drivers so far included in a single config file, which is easily editable to suit the circumstances.So far, the browser drivers controlled by RatDriver are Chrome, Firefox, Edge, PhantomJS, Internet Explorer and Opera. Both Appium and HTMLUnit are intended additions for the v1.0 release. The default settings have been extensively tested against each release, so one can always be assured of a fallback point if one chooses to fine tune any settings.

2. The code race issue that every automator runs into on a daily basis is perhaps on of the most frustrating part of using Selenium. Most test web servers run very much slower than the Selenium WebDriver and test departments have to find ways of slowing down bits of their Selenium code.

    RatDriver uses the ExpectedConditions functionality from the WebDriver.Support library to utilise the existing functionality from within WebDriver itself. These wait for a particular condition to be asserted before allowing the test to continue, whether that takes a millisecond or up to the specified maximum timeout period. Provided the maximum timeout is set correctly for the server you are using, the tests will wait only as long as the time the items take to get to the condition required.

3. Unhandled exceptions are the bane of most test automation. Many automators spend half of each day writing tests and the other half debugging why they aren't working. Errors thrown by components have error messages written for the tech-savvy tester, but confusing as hell for the intermediate or beginner at automation.

    RatDriver converts the exceptions thrown in Selenium and its accompanying drivers into plain English. Yes, the stack trace and exception details are still available for the more experienced automator to pour over, but the less confident automator can be assured of some built in advice from RatDriver.

## Getting Started #

1. [Creating a RatDriver instance](https://github.com/LiberatorTestTools/Liberator/wiki/Creating-a-RatDriver-Instance)
1. [Browser navigation](https://github.com/LiberatorTestTools/Liberator/wiki/Browser-Navigation)
1. [Finding elements](https://github.com/LiberatorTestTools/Liberator/wiki/Finding-Elements)
1. [Browser & driver management](https://github.com/LiberatorTestTools/Liberator/wiki/Browser-&-Driver-Management)
1. [Switching between elements](https://github.com/LiberatorTestTools/Liberator/wiki/Switching-Between-Elements)
1. [Driver Actions](https://github.com/LiberatorTestTools/Liberator/wiki/Driver-Actions)
1. [Using cookies](https://github.com/LiberatorTestTools/Liberator/wiki/Using-Cookies)