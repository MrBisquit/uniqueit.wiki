Once you've imported the library, you can use the example below to help you.
```
List<string> list = new List<string>();
list.Add("test");
list.Add("test@example.com");
Console.WriteLine(uniqueit.Identity.GenerateUUID(list, 5));
```
That should return `x@@paoeopeoxttaeoe.@atc.s`