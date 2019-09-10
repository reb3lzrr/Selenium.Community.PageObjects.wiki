The PageObjectFactory allows the user to decorate a both a single item (`IWebElement`) as multiple items (`IEnumerable<IWebElement>`) with the `FindsByAttribute`. Even though they are decorated with the same attribute, interaction will be different.

### Single item
When dealing with a single item property, the PageObjectFactory expects at least one occurrence on the page. When no element is found, the proxy applied by the PageObjectFactory will wait until at least one occurrence is found. The default timeout is 10 seconds and can be modified. When this limit is reached, a `NoSuchElementException` is thrown. Another interaction is that we can gracefully recover from a `StaleElementReferenceException` by simply retrying to find the element.

### Multiple item
- Waits until the element is found, if not, a `NoSuchElementException` is thrown.
- When a `StaleElement`

Multiple items:
- Always returns a live representation of the page, 