**Question 2: Week Beginning 29/10/2018**

### What do you understand by Observer,Observable,Subscribers? What is BackPressure?
### What are "hot" and "cold" Observables?

Reactive Streams API consists of four important interfaces

1) *Publisher* (Observable) - emits the data. This can be anything which has a stream of data to emit. It has one method subscribe()
2) *Subscriber* - The Subscriber subscribes to the Publisher for data. There are 3 channels of communication between the publisher and subscriber namely data channel to receive data ( onNext method), error channel (onError method) and completion channel ( to signal completion of data -onComplete method)
3) *Subscription*- is the session the subsriber has with the publisher. It has two methods request(n) and cancel()
4) *Processor* - is both a Publsher and Subscriber. It acts as subscriber to the upstream data and a publisher to the data flowing downstream


**HOT AND COLD Observables**

An Observable can be hot or cold depending upon when it starts emitting the items. If an Observable starts emitting elements immediately after its creation, it becomes a hot Observable.
A HOT Observable may begin emitting items as soon as it is created, and so any observer who later subscribes to that Observable may start observing the sequence somewhere in the middle. Examples of items emitted by a hot Observable might include mouse & keyboard events, system events, or stock prices.

A COLD Observable, on the other hand, waits until an observer subscribes to it before it begins to emit items, and so such an observer is guaranteed to see the whole sequence from the beginning. Examples of items emitted by a cold Observable might include the results of a database query, file retrieval, or web request.

Most common analogy. "Hot" Observable is like a "radio station", where All of the listeners that are listening to it at this moment listen to the same song. A cold Observable is a music CD. Many people can buy it and listen to it independently.


**Back Pressure**

Back pressure happens when the "source" of information "overflows" the "consumer" with data. Java 9  Flow API doesn't provide any APIs that facilitate creating a mechanism to handle backpressure. Usually there are 3 ways to handle back pressure. BUFFER (buffer the data and send it when the subscriber is able to handle), DROP (drop the data), LAST (keep the last value)