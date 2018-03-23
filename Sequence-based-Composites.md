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
 * Explicitly define nesting of sequences.
