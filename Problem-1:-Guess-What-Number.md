Say, we need to split a sequence into batches each batch having one element or as many elements as possible their total size not exceeding a given numeber. Provided we have a function that can be used to measure the size of an element, we can implement a function `toBatched: int -> ('a -> int) -> seq<'a> -> seq<'a[]>` 

Consider the following implementation:

```f#
let toBatched batchSize getElemSize inSeq =
    if inSeq |> isNull then nullArg "inSeq"
    if batchSize <= 0 then invalidArg "batchSize" "Batch size must not be 0 or negative."

    // Here we extract a batch from an input sequence.
    // We do this recursively, passing the amount of remaining
    // space in batch as a parameter, plus a tuple comprising
    // the batch under construction and the remaining sequence
    // we have to walk through.
    let rec getBatchAndRest roomLeft batchAndRest = 
        let (batch, rest) = batchAndRest
        rest
        |> Seq.tryHead
        |> function
           | None -> batchAndRest
           | Some (head, size) -> let roomLeftNew = roomLeft - size
                                  batch
                                  |> function
                                     | [||] -> getBatchAndRest roomLeftNew ([|head|], rest |> Seq.tail)
                                     | _ -> if roomLeftNew < 0
                                            then batchAndRest
                                            else getBatchAndRest roomLeftNew ([|head|] |> Array.append batch, rest |> Seq.tail)

    let rec getBatches weightedInSeq =
        seq {
                match getBatchAndRest batchSize ([||], weightedInSeq) with
                | [||], _ -> yield! []
                | p, r -> yield p
                          yield! getBatches r
        }

    inSeq |> Seq.map (fun x -> x, getElemSize x) |> getBatches
```
We also have a C# interface to that function:
```f#
open System
open System.Collections.Generic
open System.Linq
open System.Runtime.CompilerServices

open Transforms

[<Extension>]
type EnumerableExtensions () =
    [<Extension>]
    static member inline AsBatched (source: IEnumerable<'T>) (batchSize: int) (getElementSize: Func<'T, int>) =
        if source |> isNull then nullArg "source"
        if batchSize <= 0 then invalidArg "batchSize" "Batch size must not be 0 or negative."

        Enumerable.AsEnumerable(toBatched batchSize getElementSize.Invoke source)
```
Now, we have an interesting and useful C# test that will check if the element size calculation function is misused by a function. The test is as follows:
```c#
using System;
using System.Collections.Generic;
using System.Linq;

using Xunit;

namespace Wierd
{
    public class AsBatchedTests 
    {
        [Fact]
        public void GetElementSizeRedundantCallsTest ()
        {
            var callsCount = 0;
            var inputSequence = Enumerable.Range(1, 10);
            var batches = inputSequence.AsBatched(10, x =>
                {
                    callsCount++;
                    return x;
                })
                .Take(2)
                .ToArray();

            Assert.Equal(6, callsCount);
        }
    }
}
```
Will you guess what the actual `callsCount` will be?


