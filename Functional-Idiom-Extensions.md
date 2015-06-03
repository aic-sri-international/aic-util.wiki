# Functional Idiom Extensions
Originally, AIC-Util had its own Function and Predicate definitions. However, as these overlapped with [Guava's functional idioms](http://code.google.com/p/guava-libraries/wiki/FunctionalExplained), it was decided to use these instead in order to improve interoperability between the libraries.

### Extensions
In addition to Guava's [Function](https://github.com/google/guava/blob/master/guava/src/com/google/common/base/Function.java) and [Predicate](https://github.com/google/guava/blob/master/guava/src/com/google/common/base/Predicate.java) definitions, AIC-Util adds the following:<br>

##### N-ary Versions
Of Functions and Predicates that take 0 or more than 1 argument:<br>
* [Nullary](https://github.com/aic-sri-international/aic-util/blob/master/src/main/java/com/sri/ai/util/base/NullaryFunction.java), [Binary](https://github.com/aic-sri-international/aic-util/blob/master/src/main/java/com/sri/ai/util/base/BinaryFunction.java), and [Ternary](https://github.com/aic-sri-international/aic-util/blob/master/src/main/java/com/sri/ai/util/base/TernaryFunction.java) Function definitions.
* A [Binary Predicate](https://github.com/aic-sri-international/aic-util/blob/master/src/main/java/com/sri/ai/util/base/BinaryPredicate.java) definition.

##### Procedures
[Binary](https://github.com/aic-sri-international/aic-util/blob/master/src/main/java/com/sri/ai/util/base/BinaryProcedure.java) and [Ternary](https://github.com/aic-sri-international/aic-util/blob/master/src/main/java/com/sri/ai/util/base/TernaryProcedure.java) procedure definitions have also been declared. Similar to Functions in intended usage except that they do not return a value and can have side effects.