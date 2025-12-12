Spread Operator (`..`)
- The `..` inside a collection expression expands another collection into the new one.

```
//create  collection (Array)
int[] numbers = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10];

//using ".." spread element to expand a collection
IEnumerable<int> moreNumbers = [..numbers, 11, 12, 13];

//Print the Output to Console Window
Console.WriteLine(string.Join(';',moreNumbers));

//Output : 1;2;3;4;5;6;7;8;9;10;11;12;13
```
