### IEnumerable&lt;T&gt;[] EnumerableExtensions.AsPartitioned&lt;T&gt;(IEnumerable&lt;T&gt; source, int numberPartitions)
#### F#: Seq.partition: (numParts: int) -> (source: seq&lt;'T&gt;) -> seq&lt;'T&gt; []

Splits the source sequence into an array of sequences.

The function uses deferred execution. The resulting sequences will not be generated until they are enumerated as shown in the diagram below.

![AsPartitioned diagram](https://raw.github.com/wiki/vkamiansky/composite/diagrams/AsPartitioned.svg?sanitize=true)