# Ilities of software architecture ( [Reference](https://sites.google.com/site/craigandera/craigs-stuff/scalability-considerations/five-considerations-for-large-scale-systems))
* Availability
* Reliability
* Scalability - A system is said to be scalable if it can handle an increased load without redesign
* Manageability
* Security

Some interesting design questions - [Ref](https://dev.to/fahimulhaq/top-10-system-design-interview-questions-for-software-engineers)
* Design URL shortner ( TinyURL/bitly )
  - How to generate a unique ID for each URL?
  - How would you generate unique IDs at scale (thousands of URL shortening requests coming every second)? *How would your service handle redirects?
  - How would you support custom short URLs?
  - How to delete expired URLs etc.?
  - How to track click stats?
* Design YouTube, Netflix or Twitch (a global video streaming service) - [Netflix actual design](https://www.youtube.com/watch?v=psQzyFfsUGU)
* Design Facebook Messenger or WhatsApp (a global chat service)
* Designing Quora or Reddit or HackerNews (a social network + message board service)
* Design Dropbox or Google Drive or Google Photos (a global file storage & sharing service)
* Design Facebook, Twitter or Instagram (a social media service with hundreds of millions of users)
* Design Uber or Lyft (a ride sharing service)
* Design a Web Crawler or Type-Ahead (search engine related services)
  - How to store previous search queries?
  - How to keep the data fresh?
  - How to find the best matches to the already typed string?
  - How to handle updates, and the user is typing too fast?
  - How to find new web pages?
  - How to prioritize web pages that change dynamically?
  - How to ensure that your crawler is not infinitely stuck on the same domain?
* Design an API Rate Limiter (e.g., for Firebase or Github)
* Design Yelp or Nearby Places/Friends (a proximity server)
* Design email broadcasting or alerting system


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


