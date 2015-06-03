# Collections
Several collection based classes are included with AIC-Util. Capabilities they cover can be grouped as follows:

### Simplifying Iterator Implementations
[EZIterator](https://github.com/aic-sri-international/aic-util/blob/master/src/main/java/com/sri/ai/util/collect/EZIterator.java) and its variant [EZIteratorWithNull](https://github.com/aic-sri-international/aic-util/blob/master/src/main/java/com/sri/ai/util/collect/EZIteratorWithNull.java) are abstract classes that are intended to make the implementation of iterators easier. [CharactersAsStringsIterator](https://github.com/aic-sri-international/aic-util/blob/master/src/main/java/com/sri/ai/util/collect/CharactersAsStringsIterator.java), [DepthFirstIterator](https://github.com/aic-sri-international/aic-util/blob/master/src/main/java/com/sri/ai/util/collect/DepthFirstIterator.java), and [ZipIterator](https://github.com/aic-sri-international/aic-util/blob/master/src/main/java/com/sri/ai/util/collect/ZipIterator.java) are concrete implementation examples of these abstract classes.

### Enumerating Collections of Objects
[CartesianProductEnumeration](https://github.com/aic-sri-international/aic-util/blob/master/src/main/java/com/sri/ai/util/collect/CartesianProductEnumeration.java) lets you enumerate over the cartesian product of lists of lists of elements, without needing to instantiate the product to do so. For example, if you have 2 lists each of which has two elements:<br>
```
[list_1_Element_1, list_1_Element_2]
[list_2_Element_1, list_2_Element_2]
```
and you enumerate fully, the cross product elements will come out in the following order:<br>
```
[list_1_Element_1, list_2_Element_1]
[list_1_Element_1, list_2_Element_2]
[list_1_Element_2, list_2_Element_1]
[list_1_Element_2, list_2_Element_2]
```

[IntegerIterator](https://github.com/aic-sri-international/aic-util/blob/master/src/main/java/com/sri/ai/util/collect/IntegerIterator.java) lets you iterate over a given integer interval:<br>
```
[start, [end, (end+increment-1)]]
```
with a specified increment for picking out the elements from the interval to be enumerated.

### Disjoint Sets
[DisjointSets](https://github.com/aic-sri-international/aic-util/blob/master/src/main/java/com/sri/ai/util/collect/DisjointSets.java) provides a data structure for maintaining a collection of disjoint dynamic sets.
