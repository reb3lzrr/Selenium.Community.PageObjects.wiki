Previously, PageObjects have been flat, which imposed challenges when PageObjects got a little complicated.  `Selenium.Community.PageObjects` allows the programmer to make nested PageObjects, increasing readability and improving encapsulation.

## Overview

A nested PageObject is marked and detected with Selenium's interface `IWrapsElement`.  

When `PageObjectFactory.InitElements()` is called, child PageObjects will also be instantiated and populated. However, the factory's scope is now limited to the `ByAttribute` on the parent's member.

### Example

We'll use NuGet's Version History as an example, please refer to the screenshot and PageObject below.

The page contains four versions as indicated by the screenshot, these records match the CSS selector `#version-history tbody tr`. 

The member `NuGetPageObject.VersionHistory` is marked with this CSS selector in its `ByAttibute`. Because `Version` implements `IWrapsElement` it is considered a nested PageObject. Therefor four instances of the `Version` class will be created. Every member of this class will be located relative to its `#version-history tbody tr`

![Test](https://i.imgur.com/JZ7M9Xj.png)

```csharp
public class NuGetPageObject
{
    [FindsBy(How.CssSelector, "#version-history tbody tr")]
    public IEnumerable<Version> VersionHistory { get; set; }

    public class Version : IWrapsElement
    {
        public IWebElement WrappedElement { get; set; }

        public Version(IWebElement wrappedElement)
        {
            WrappedElement = wrappedElement;
        }
        
        public bool IsCurrent => WrappedElement.GetAttribute("class").Equals("bg-info");

        [FindsBy(How.CssSelector, "td:nth-of-type(1)")]
        public IWebElement Versionnumber { get; set; }

        [FindsBy(How.CssSelector, "td:nth-of-type(2)")]
        public IWebElement Downloads { get; set; }

        [FindsBy(How.CssSelector, "td:nth-of-type(3)")]
        public IWebElement LastUpdated { get; set; }
    }
}
```

### Constructor parameters
As shown in the example, nested PageObjects can have parameters in their constructor. This gives the programmer the freedom to -for example- wait Explicitly for something to happen or not happen. The list of supported types are:

* `IWebElement`
* `ISearchContext`
* `IWebDriver`