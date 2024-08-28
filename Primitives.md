# Introduction
ParserSharp executes various parsing actions and operations using primitives. A primitive is a class that defines what a parser can do. This design enables users to extend parser behavior and incorporate their own features as needed.


### IParserPrimitive
All the primitives share some common features which is enforced by the interface `IParserPrimitive`. This guarantees that all the primitives can parse text or influence the parser in different ways.
```cs
public interface IParserPrimitive
{
	ParseResult Parse(ReadOnlySpan<char> textToParse);
	string GetTokenName();
}
```

### FromText
Used to convert basic string or text into an instruction for parser. Supported overloads : 
```cs
public Parser FromText(string text);
public Parser FromText(ReadOnlyMemory<char> text);
```

### Then
Used to chain different parsers together to create a more complex parsing mechanism. Supported overloads : 
```cs
public Parser Then(Parser parser);
```