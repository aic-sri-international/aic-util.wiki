# Experiment Runner
A common need in computer science research is to run experiments, collect results and plot them for publication. This [library](https://github.com/aic-sri-international/aic-util/tree/master/src/main/java/com/sri/ai/util/experiment) addresses this need by using the [[range operations|Data Matrices Mini Language]] declarative mini-language and the [[Gnuplot|Gnuplot Java API]] library.

Here is a typical use of the library:<br>
```java
experiment(
        "file", "false",
        "title", "The more samples, the less variance",
        "xlabel", "Number of samples",
        "ylabel", "Average of Uniform[0,1] + mean - 0.5",
        "some unused variable that could be used if we wanted to", 10,
        
        new Dimension("mean", Util.list(2, 3)),
        new Dimension("numSamples", 1, 200, 1),
        
        averageOfNumSamplesOfUniformPlusCurrentMeanMinusZeroPointFive,
                                
        new DataSeriesSpec("mean", Util.list(
                        Util.list("title 'mean 2'", "w linespoints"),
                        Util.list("title 'mean 3'", "w linespoints"))));
```
Please see Javadoc documentation for more details.