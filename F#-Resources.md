* [Try F# tutorials](http://www.tryfsharp.org/Learn/getting-started)
* [F# match expression](http://fsharpforfunandprofit.com/posts/match-expression/)
* [F# troubleshooting guide](http://fsharpforfunandprofit.com/troubleshooting-fsharp/)
* [Thinking Functionally](http://fsharpforfunandprofit.com/series/thinking-functionally.html)

* [Exercises](https://github.com/tpkelly/Fsharp-training)

# Unit testing

## References required
* FsCheck
* FSharp.Core
* FsUnit.NUnit
* nunit.framework

## Setup

```
module Test

// https://github.com/fsharp/FsCheck/blob/master/Docs/Documentation.md
// https://github.com/fsharp/FsUnit
// https://code.google.com/p/unquote/

open FsUnit
open FsCheck
open NUnit.Framework
```

## Example testing

```
[<Test>]
let ``Map empty list returns empty list``() =
    mapList (fun x -> x * 2) []
    |> should equal []
```