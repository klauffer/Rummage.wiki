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

protected static HashSet<IndexItem> LocalData = new HashSet<IndexItem>()
        {
            new IndexItem("1", "Homer Simpson"),
            new IndexItem("2", "Marge Simpson"),
            new IndexItem("3", "Bart Simpson"),
            new IndexItem("4", "Lisa Simpson"),
            new IndexItem("5", "Maggie Simpson"),
            new IndexItem("6", "Abraham Jebediah Simpson"),
            new IndexItem("7", "Ned Flanders"),
            new IndexItem("8", "Moe Szyslak"),
            new IndexItem("9", "Milhouse Van Houten")
        };
```