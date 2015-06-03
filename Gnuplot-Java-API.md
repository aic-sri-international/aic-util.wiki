# Gnuplot Java API
[Gnuplot](http://www.gnuplot.info/) is free, open-source software for plotting mathematical graphs. This [library](https://github.com/aic-sri-international/aic-util/tree/master/src/main/java/com/sri/ai/util/experiment) provides a Java API for using Gnuplot.

Here is an example of its usage:<br>
```java
plot(
        Util.list( // precommands
                        "persist",
                        "set term postscript color",
                        "set output 'test.ps'",
                        "set xlabel 'Time'",
                        "set ylabel 'Intensity'"
        ),
        Util.getIteratorNullaryFunction(Util.list(10,20,30,40)), // xSeries
        Util.list( // list of ySeries
                        new DataSeries<Integer>(
                                        Util.list("title 'random sequence 1'", "w linespoints"),
                                        Util.list(1,2,4,3)
                                        ),
                        new DataSeries<Integer>(
                                        Util.list("title 'random sequence 2'", "w linespoints"),
                                        Util.list(5,4,3,2)
                                        )
                        )
        );
```
Please see Javadoc for more details.
