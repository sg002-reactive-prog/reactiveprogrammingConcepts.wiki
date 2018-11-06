**Question 1: ( Week Beginning 22/10/2018)**
## What is Reactive Programming? Why should I use it?

**Answer 1 ( from @zam)**
1) Reactive programming is programming with asynchronous data streams coming from different systems and source.

2) The level of the data is not like 10 years ago. This situation has become evident especially now with the relation between mobile phone and internet traffic.
Programming in reactive way, allows systems to be more responsive in their interactions with users

**Answer 2 ( from @Amr Gawish)**
1) Reactive systems are like real life behaviour when you try to minimise the idle time through delegating tasks. It is like ordering a coffee from a Barista in Starbucks and how the Barista takes different orders and then makes the coffee and then call for the person to take their order while they can engage their time in playing in their mobile - let’s be frank here - in the meantime.
2) The reactive system helps create software that is highly responsive, highly loose coupled and highly performant, that introduces little to no bottlenecks and fail safely! (Theoretically at least!)

**Answer 3 ( from @lakshmi)**

There are lot of explanation about reactive programming on the internet. If you think about it Reactive Programming actually is not new, we are aware of the basic concepts it tries to achieve. it is an architecture model which emphasizes on four well known important concepts to build scalable and response applications.

Let's start with the formal definition defined in the Reactive Manifesto https://www.reactivemanifesto.org/
Reactive Programming is about creating an architecture that is
 1. *Elastic* - must stay responsive under various loads i.e scale up/down based on load. With the cloud infrastructure this is getting more and more easier to achieve.
 2. *Message Driven*  - to achieve loose coupling between systems, they need to communicate with asynchronous messages
 3.  *Responsive* - respond to requests in a reasonable time
 4. *Resilient* - must stay responsive on failures (like timeout communicating to a downstream service or database, 500 errors etc). It must know how to handle errors gracefully.


To pick an example from Wikipedia
In an imperative programming setting, a:=b+c would mean that a is being assigned the result of  b+c in the instant the expression is evaluated, and later, the values of  b and  c can be changed with no effect on the value of  a. On the other hand, in reactive programming, the value of a is automatically updated whenever the values of  b or  c change, without the program having to re-execute the statement  a:=b+c to determine the presently assigned value of  a.

So everything in reactive programming world is a "*stream of data*". Reactive Programming takes functional programming to the next level.
Reactive extensions provide tools to combine, transform or filter stream of data. You listen to the stream of data and react to it.

*Why should I use reactive programming? Why do we need a new framework like RxJava? Can't we not achieve this what we already have like multithreading Futures/Completables?*

The problem with Futures is that they provide low level of abstraction. Ideally, we want to abstract low level stuff and concentrate on _"what"_ we what to do instead of  _"how"_ we want to do. They are hard to compose and once we do a "get" on a Future we block there which results in poor resource utilisation. Another problem with this is that there is no clean way to deal with exceptions.

Reactive Programming extensions provide fluent API to handle streams of data.

Although the concepts sound familiar it is not easy to understand reactive programming concepts especially when we are used to imperative programming. In the next set of questions, we will try to tackle it effectively with more examples

Some links I found really useful

https://medium.com/corebuild-software/why-you-should-learn-reactive-programming-51b6ffc31425
https://gist.github.com/staltz/868e7e9bc2a7b8c1f754
http://2015.jokerconf.com/talks/venkat2/

** Difference between Reactive Programming and Reactive Systems **

**Answer 4 ( from @Rakesh Singh Chauhan)**
I read about reactive programming and Reactive system from  https://www.oreilly.com/ideas/reactive-programming-vs-reactive-systems and my brief take on it as follow.

Reactive programming is a subset of asynchronous programming and a paradigm where the availability of new information drives the logic forward rather than having control flow driven by a thread of execution.
It supports decomposing the problem into multiple discrete steps where each can be executed in an asynchronous  and non-blocking fashion, and then be composed to produce a workflow-possibly unbounded in its inputs and outputs
Asynchronous is very important technique in reactive programming since it allows for non-blocking execution-where threads of execution competing for a shared resource don’t need to wait by blocking, and can as such perform other useful work while the resource is occupied.
Reactive programming is generally event-driven, in contrast to reactive systems, which are message-driven.
The application program interface (API) for reactive programming libraries are generally either:
Callback-based—where anonymous side-effecting callbacks are attached to event sources and are being invoked when events pass through the dataflow chain.
Declarative—through functional composition, usually using well-established combinators like map, filter, fold etc.

