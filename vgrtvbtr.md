<img src="https://unsplash.com/photos/zu0byuiwRW4">

So you’ve heard about streaming, but are not quite sure how it differs from batch processing. Maybe the concepts of streams seem foreign, and are difficult to wrap your head around. Perhaps the use case for streams is mystifying and unclear. Let’s take a look at streams from a high level.

# What is Data Streaming?

Streaming is a way to consume and manipulate large sets of data, usually of an unknown size. It even supports data sets of an infinite size, allowing you to take data as it comes in and perform many operations on it. This is called an unbounded stream.

Streaming can be used in multiple applications, such as video game activity, GPS data tracking, and log file monitoring. There are likely times you have used streaming and didn't even know it! For this article, we are going to be discussing large data set streaming.

# Batching, Micro-Batching, and Streaming... Choosing the Right Tool For the Right Job

<img src="https://pixabay.com/photos/confused-muddled-illogical-880735/">

There are many ways to approach big data processing. Choosing an approach depends on the application and the type of data being processed. Three common approaches are batch processing, micro-batching, and streaming.  Let's take a look at some advantages and disadvantages for each:

Batching data is great for processing large data sets, when memory and latency are not a concern. This allows you to get a lot of data at a time that can be consumed, compared, and evaluated together. The key to batching is to group data intelligently. Unfortunately, batching can be slow, since the batch buffer needs to fill up before data can be processed. It also makes scaling your application difficult, since you don't want data to be processed more than once.

Micro-batching is an identical concept to  data batching, but operates on much smaller chunks. This allows the buffer to fill up faster, leading to a smaller memory footprint and faster buffer fill times. Unfortunately, micro-batching can still lead to longer-than-desired latency, especially when needing to process data in near-real-time. It also doesn't completely solve the scaling issue.

Streaming is as close to real-time data processing as we have today. It allows data to be put into the system and processed one at a time by keeping a continuous connection open to the data source. Each time a piece of data is added to the data source, it is pulled into the data stream and processed. This is referred to as incremental data processing. At the time of processing a single piece of data, the only things the system knows about is any existing state and that one piece of data. We'll talk more about state in a minute.

Since each record is processed one at a time, and the order is guaranteed, scaling becomes significantly easier. Multiple different processors can consume the same data without fear of slowing the entire system or having data out of order. It’s even possible to run multiple instances of the same processor, each picking up the next record to be processed.

Most streaming frameworks allow you to batch data as well, such as gathering data and processing when you reach a certain limit, or sending batches out after a certain period of time. There are also more advanced techniques, such as sliding windows, session windows, and snapshot windows. These techniques are outside the scope of this article, but if you’re interested in learning more, check them out here: https://docs.microsoft.com/en-us/azure/stream-analytics/stream-analytics-window-functions.

# Working With Streams

Working with streams is a very different mindset than most developers are used to. When working with sets of data, developers are used to thinking about Lists, Arrays, and Maps. While some analogies can be pulled from these, they are all a small set of finite data able to be housed in-memory. Processing can then be done on the entire set at a time.

When thinking about streams, it's important to understand that the size of the data set is unknown, and assumed to be extremely large or infinite. Due to this, streaming functions operate on a single piece of data at a time, however, the code is written as if it is operating on the whole stream at once, which can easily lead to confusion.

Let's take an example and see how single-element data processing works. We are going to track the GPS location of a boat in the ocean and send it to another application to display it in a UI in real-time. Here's what it might look like, in a pseudo-code style, to process that data.

```scala
var dataSource = Source.openStream();
dataSource.map(entry => convertToUIData(entry))
          .forEach(entry => sendToUI(entry));
```

In the above example, an element refers to boat data at that moment in time. Each element in the data stream flows through each operation in the stream, and the next element does not begin processing until the previous one is finished. This means that both the map and sendToUI methods are called for each element in the data source. The entry variable inside of the map and forEach is a single element coming from the stream of data. The way to think about streaming is as a flow of data, as opposed to a set of data.
So what happens when we want to track the velocity of the boat? Well, it's time to talk about state.

# How Does State Work?

<img src="https://pixabay.com/illustrations/matrix-network-data-exchange-1027571/">

Tracking state will allow you to have access to historical data while processing an element. For example, if you needed to see if a field has changed, you could keep the last element processed for comparison. Or maybe you need to keep a rolling average of some field. State allows you to keep data around longer than just when it is being processed.

There are many ways to keep state, depending on which streaming framework you choose. Most frameworks allow you to keep state in a database, memory, or a combination of the two. Let's take the most simple and unsafe way of tracking state: in memory with no backups.

In our example above, we want to begin tracking the velocity (AKA speed with direction) of the boat. This is achievable by a simple formula: `(positionNow-positionBefore) / (timeNow-timeBefore)`

In order to use this formula, we need to keep the last position and time of the boat. Let's try it out!

```scala
var lastBoat = null;

var dataSource = Source.openStream();
dataSource.map(entry => calculateVelocity(entry, lastBoat))
					.forEach(entry => lastBoat = entry)
					.map(entry => convertToUIData(entry))
					.forEach(entry => sendToUI(entry));
```

Remember, each function called on the data stream applies to each element of data in order that it was received. It’s also important to remember that each data entry will flow through the entire process before the next one begins processing.

The trick with state is figuring out fault tolerance. In the event that your system crashes or needs to be restarted, it is typically desirable to not lose any data. This is not a topic we will dive into here, as it is largely dependent on the streaming framework you choose to use.

# When Should You Use Streams?

Okay, we've covered a lot of ground, and you're still with me! Excellent! Now let's quickly discuss what streams are useful for, and what they aren't.

The main benefits of streaming come from their ability to process large amounts of data in an incremental fashion. This opens the door for real-time data processing, as well as breaking down large data sets into single pieces of data. The data is also in a guaranteed order, allowing deterministic processing and replayability.

A great use case for streams would be when real-time data is needed to be processed. Imagine a Formula-1 pit technician watching data about the vehicle during a race on a monitor; they cannot wait for data to be batched together, they need data available immediately, and it needs to be accurate. Or you can imagine a log file monitoring system for an Air Traffic Controller. If the system crashed, lives could be at stake. So, as soon as the system logs an error, people need to be notified.

If you need to do some deep analysis across multiple pieces of data, streaming might not be the right solution. There are many applications that do not support streaming yet, and it may not make sense to replace a large batch processor with streaming. Obviously, this will depend on the business's needs, as well as budget.

Batch processing is excellent when a larger amount of data needs to be processed, and processing time is not a concern. Imagine writing an application to count votes for an election. There is a lot of data that needs to be processed, but it is not critical to be done in real-time. Or imagine processing bank transactions between closing and opening hours of a bank. 

# Conclusion

So, have I convinced you to give streaming a try? Do you at least have a better understanding of what streaming is? I sure hope so.

If you would like to see an example using streaming, check out the toy project we built over at https://github.com/augustwenty/go-crash. It uses the example of tracking a boat’s GPS that we talked about above, but it is using Apache Kafka, Apache Flink, Scala, and Golang to create all the necessary pieces.

If you want to learn more about when you should use streaming versus batching, here are some great resources for you to take a look at:

https://www.bmc.com/blogs/what-is-batch-processing-batch-processing-explained/

If you are interested in learning more about streaming, here's a few tools that might be worth looking into. However, these are not the only streaming tools available, and may not be the best ones for your situation.

Apache Kafka - Queue based system. Excellent for sending data between multiple microservices, as well as data ingestion into a streaming application.

Apache Flink - Streaming framework. This includes multi-node processing, parallelization, and fault tolerance built in. Works with Java and Scala

So why not give it a try? Whether it is large data processing, or real-time applications, streaming might be able to help you solve the problem.
