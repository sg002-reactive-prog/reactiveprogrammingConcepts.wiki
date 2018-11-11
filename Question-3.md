**Question for week beginning 5/11/2018**

 ### Back Pressure
###  Explain the different strategies to handle back pressure with examples, What are the pros and cons of each strategy? 

@channel
Some simple examples of how backpressure is handled in RxJava2 with Flowable
https://github.com/sg002-reactive-prog/reactiveprogrammingConcepts/tree/master/src/main/java/com.example.reactiveprogamming/backpressure

Key takeaway, the strategy to handle backpressure depends on the use case. For example if you are at a toll booth but are delayed collecting money at the toll, you still want to keep track of all the cars who visited the stall so that you can collect money later on
(In this case you might want to use the BUFFER strategy). But for other cases where you don't really care about the previous value, but all you need is the most recent value you could use LATEST.

The factory methods to specify the strategy are really helpful, instead of handling it ourselves. Also in some situations there might be no need to handle back pressure, the use case might be very simple and we need not complicate it by using Flowable, we could use just the Observable with simpler interface in such situtations