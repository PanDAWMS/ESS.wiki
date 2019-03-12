Welcome to the EventStreamingService(ESS) wiki!

EventStreamingService is a streaming service to deliver fine-grained input objects access.

ESS deployment architecture

- ESS is a **fine-grained Content Delivery Network(CDN)**.
  * one Head Service
  * multiple Edge Services.
- The **Head Service**
  * manages bookkeepings
  * brokers between different Edge Services.
- The **Edge Service**
  * heartbeat to the Head Service
  * preprocess files(pre-caching, splitting, decompossing, combining and son on)

![Here is the ESS deployment architecture](https://github.com/PanDAWMS/ESS/blob/master/doc/design/images/ESS_fullmap.png)

