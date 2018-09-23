# Ilities of software architecture ( [Reference](https://sites.google.com/site/craigandera/craigs-stuff/scalability-considerations/five-considerations-for-large-scale-systems))
* Availability
* Reliability
* Scalability - A system is said to be scalable if it can handle an increased load without redesign
* Manageability
* Security

Some interesting design questions
* Design twitter trending system
  - [Designing twitter trending system ](http://blog.gainlo.co/index.php/2016/05/03/how-to-design-a-trending-algorithm-for-twitter/)
  - [Batch pipeline design](https://medium.com/capitalonetech/batch-and-streaming-in-the-world-of-data-science-and-data-engineering-2cc029cdf554)
  - [Real time streaming](https://www.confluent.io/blog/building-real-time-streaming-etl-pipeline-20-minutes/)

* Design whats app messaging system
  - [Reference video](https://www.youtube.com/watch?v=5m0L0k8ZtEs)
  - Features
    - Send simple text message
    - Acknowledgements: Sent, Delivered, Read
    - Group messaging
    - Storing user messages in google drive
  - Monetization
    - Collecting user messages for analytics, Paid stickers, usage limits

Distributed queue design in netflix using Redis and Dynamo - [Ref](https://medium.com/netflix-techblog/distributed-delay-queues-based-on-dynomite-6b31eca37fbc)


* Design email broadcasting system