# Welcome to the ParserSharp documentation!

## Philosophy
Ergonomics are the top priority. Parsing is typically just a minor part of writing a program and rarely becomes a performance bottleneck in applications. Moreover, there are usually other ways to enhance performance before the library would be a limiting factor. Nonetheless, we strive to make the library as efficient and performant as possible. When there's a trade-off between ease of use and performance, we aim to offer alternative options for specialized users who need that extra level of performance.


## API and examples.
### Creating a basic parser.
```cs
var parser = new Parser()
    .FromText("123");

var result = parser.Parse("1234");
// Success = true, Result = "123", CursorPosition = 3
```


### Adding a Token name to parsers
Token names are used to group multiple parsers or literals together. If the parsers fail, the error message will display something like `Expected: TokenName, Found: text.`
```cs
var parser = New Parser()
    .FromText("123")
    .TokenizeAs("Number");
```


### Chaining Parsers together
It is possible to change parsers or literals together using `Then` primitive.
```cs
var foo = new Parser()
	.FromText("123");

var bar = new Parser()
	.FromText("0")
	.Then(foo);

var result = bar.Parse("0123");
```

### ParseResult
The `ParseResult` struct is designed to keep track of various parsing outcomes. It can currently be used to:

- Monitor the success of a parsing operation with the `Success` field.
- Review the parsing outcomes using the `Result` field.
- Determine how much text was parsed with the `CursorPosition` field.