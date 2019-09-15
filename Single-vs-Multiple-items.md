The `PageObjectFactory` allows the user to decorate a both a single item (`IWebElement`) as well as multiple items (`IEnumerable<IWebElement>`) with the `FindsByAttribute`. Even though they are decorated with the same attribute, interaction will be different.

### Single item

When dealing with a single item property, the `PageObjectFactory` expects at least one occurrence on the page. When no element is found, the proxy applied by the `PageObjectFactory` will wait until at least one occurrence is found. When this limit is reached, a `NoSuchElementException` is thrown. Another interaction is that we can gracefully recover from a `StaleElementReferenceException` by simply retrying to find the element. The default timeout is 10 seconds and can be modified.

### Multiple items

When the `PageObjectFactory` encounters a member of type `IEnumerable<>` it always returns a live representation of the found Elements. It will never throw a `NoSuchElementException`, instead it'll simply fill the member with an empty collection.

This can be problematic when the test code executes faster than the page itself, like when you're executing a search; It could be possible that the results have not yet loaded yet, while the test already drew the conclusion that no results match your search query. 

It'll require an additional explicit condition to make sure the test is blocking and in-sync with the page. The `WaitUntil` extension method is provided to do just that.

```csharp
public string[] Search(string query)
{
    this.SearchBar.SendKeys(query);
    return this.Results.WaitUntil(x => !this.IsLoading());
}
```

