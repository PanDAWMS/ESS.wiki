Welcome to the EventStreamingService(ESS) wiki!

EventStreamingService is a streaming service to deliver fine-grained input objects access.

ESS deployment architecture

- ESS is a fine-grained Content Delivery Network(CDN).

  It includes one Head Service and multiple Edge Services.
- The Head Service manages bookkeepings, brokerages between different Edge Services.
- The Edge Service heartbeats to the Head Service, preprocessing files(pre-caching, splitting, decompossing, combining and son on)

![Here is the ESS deployment architecture](https://github.com/PanDAWMS/ESS/blob/master/doc/design/images/ESS_fullmap.png)

