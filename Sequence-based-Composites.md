##  Structuring Data

The different approaches to group data include the following:

### Classes and Properties

Storing data in class properties is the default OOP option.

 * All properties are stored in memory.
 * Properties of different types need no boxing/unboxing.
 * Set of properties is fixed at compile time.
 * No default mechanism to tell if a property is filled.

### Dictionaries

Are appropriate for storing small sets of same type values quickly accessible by key.

 * Keys and values are all stored in memory.
 * Requires boxing/unboxing for values of different types.
 * Set of keys is defined at runtime.
 * Setting and getting value by key approaches O(1) according to [MSDN](https://msdn.microsoft.com/en-us/library/9tee9ht2.aspx).
 * Flat classes with same type properties are convertible from dictionaries and vice versa through JSON serialization/deserialization.
 * The filled values are defined by the set of keys.

### Sequences of Key/Value Pairs

A convenient way of dealing with key/value data generated on a one-by-one basis. A good option for one-pass data records processing.
 
 * Each KVP is only stored in memory while it is being processed.
 * KVP's become available for processing as soon as they are produced.
 * Requires boxing/unboxing for values of different types.

### Sequence Composites

Are an expansion of the KVP sequences idea with no key requirement. Each node in a composite is either a payload value or a sequence of nodes.

 * Each node is only stored in memory while it is being processed.
 * Nodes become available for processing as soon as they are produced.
 * Requires boxing/unboxing for payload values of different types.
 * Explicitly defines nesting of sequences.

#### Using Sequence Composites

What are the requirements for our code that we aim to satisfy by using sequence composites?

 1. We get source data and send transformed data. 3rd-party system -> memory -> 3rd party system.
 1. We want to get results as soon as possible (as soon as we have enough sorce data to produce them).
 1. We want to minimize the use of memory.
 1. We want performance.

How do these points relate to sequence composites? Sequence composites only give us benefits if we stick to the following practices  while using them.

 1. One source sequence, one pipeline, one result sequence. -> linear algorithms and their benefits.
 1. Using lazy sequences. -> we don't need to wait for the whole sequence to use its part.
 1. Using pure sequences and not stored data structures (such as arrays, dictionaries) through their sequence (`IEnumerable`) interfaces. -> better memory usage
 1. Using single pass-through sequence processing -> better performance.

The scenarios of use for sequences and sequence composites that give us benefits while using these data structures are the same.
