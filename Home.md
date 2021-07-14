Welcome to the Rummage wiki!

==========

```csharp
using Search;
using Search.FuzzySearch;

public class Mediator : IMediator
{
    var logger = new Logger();
    var searchEngine = new SearchEngine(FuzzySearchType.DamerauLevenshtein, logger);
    var result = await searchEngine.Search(searhTerm, LocalData);
}
```