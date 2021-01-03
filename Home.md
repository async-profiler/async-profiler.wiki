
# Why yet another profiler? 
[Full video answer from the author of the async-profiler](https://youtu.be/H6glyrKQlg8?list=PLNCLTEx3B8h4Yo_WvKWdLvI9mj1XpTKBr&t=67#)

Short text answer. Most of the profilers are lying and/or having a lack of features: 
* Instrumenting profilers - too slow, can't be used for production systems
* Sampling profilers - sampling your program only at safe points. That might (and usually does) hide the real place where is an optimization should be applied. 

For more information see also this article: [Why (Most) Sampling Java Profilers Are Not Good](http://psy-lob-saw.blogspot.com/2016/02/why-most-sampling-java-profilers-are.html) 

You can try on your own, try to profile this [StringBuilderTest](https://github.com/apangin/java-profiling-presentation/blob/master/src/demo1/StringBuilderTest.java) with your favourite profiler and find what takes the most of your CPU time ([video for VisualVM](https://youtu.be/H6glyrKQlg8?list=PLNCLTEx3B8h4Yo_WvKWdLvI9mj1XpTKBr&t=586))