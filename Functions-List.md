### IEnumerable&lt;T&gt;[] EnumerableExtensions.AsPartitioned&lt;T&gt;(IEnumerable&lt;T&gt; source, int numberPartitions)
#### F#: Seq.partition: (numParts: int) -> (source: seq&lt;'T&gt;) -> seq&lt;'T&gt; []

Splits the source sequence into an array of sequences.

The function uses deferred execution. The resulting sequences will not be generated until they are enumerated as shown in the diagram below.

![AsPartitioned diagram](https://raw.github.com/wiki/vkamiansky/composite/diagrams/AsPartitioned.svg?sanitize=true)

### IEnumerable&lt;T[]&gt; EnumerableExtensions.AsPaged&lt;T&gt;(IEnumerable&lt;T&gt; source, int pageSize)
#### F# (available in standard _FSharp.Core_ since version 4.4.0.0): Seq.chunkBySize: (chunkSize: int) -> (source: seq&lt;'T&gt;) -> seq&lt;'T[]&gt;

Divides the input sequence into a sequence of pages each containing at most the given number of elements.

The function uses deferred execution. The resulting sequence will not be generated until it is enumerated as shown in the diagram below.

![AsPaged diagram](https://raw.github.com/wiki/vkamiansky/composite/diagrams/AsPaged.svg?sanitize=true)

### IEnumerable&lt;T[]&gt; EnumerableExtensions.AsBatched&lt;T&gt;(IEnumerable&lt;T&gt; source, int batchSize, Func<T, int> getElementSize)
#### F#: Seq.chunkByWeight: (chunkWeight: int) -> (weigh: 'T -> int) -> (source: seq&lt;'T&gt;) -> seq&lt;'T[]&gt;

Divides the input sequence into a sequence of batches of either one element or as many elements as possible if their total size does not exceed the given number. The size of each element is obtained through the use of the given function.

The function uses deferred execution. The resulting sequence will not be generated until it is enumerated as shown in the diagram below.

![AsBatched diagram](https://raw.github.com/wiki/vkamiansky/composite/diagrams/AsBatched.svg?sanitize=true)