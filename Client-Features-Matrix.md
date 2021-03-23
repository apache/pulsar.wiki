# Pulsar client feature matrix

https://docs.google.com/spreadsheets/d/1iTzn6QnOpTYK8QQHxXRb6a25nvuTNGPPJDdUQHGBUS4/edit#gid=1784579914

This matrix is updated with the latest Pulsar release.

| Feature                                   | Java  | C++  | CGo |   Go   | Python | Node.js | WebSocket |
|:------------------------------------------|:-----:|:----:|:---:|:------:|:------:|:------:|:---------:|
| Partitioned topics                        |  ✅   |  ✅  |  ✅ |   ✅  |   ✅   |   ✅  |     ✅     |
| Batching                                  |  ✅   |  ✅  |  ✅ |   ✅  |   ✅   |   ✅  |     ✅     |
| Compression                               |  ✅   |  ✅  |  ✅ |   ✅  |   ✅   |   ✅  |     ✅     |
| TLS                                       |  ✅   |  ✅  |  ✅ |   ✅  |   ✅   |   ✅  |     ✅     |
| Authentication                            |  ✅   |  ✅  |  ✅ |   ✅  |   ✅   |   ✅  |     ✅     |
| Reader API                                |  ✅   |  ✅  |  ✅ |   ✅  |   ✅   |   ✅  |     ✅     |
| Proxy Support                             |  ✅   |  ✅  |  ✅ |   ✅  |   ✅   |   ✅  |     ✅     |
| Effectively-Once                          |  ✅   |  ✅  |  ✅ |       |   ✅   |   ✅  |     ✅     |
| Schema                                    |  ✅   |  ✅  |  ✅ |       |   ✅   |       |          |
| Consumer seek                             |  ✅   |  ✅  |  ✅ |   ✅  |   ✅   |       |          |
| Multi-topics consumer                     |  ✅   |  ✅  |  ✅ |   ✅  |   ✅   |   ✅   |          |
| Topics regex consumer                     |  ✅   |  ✅  |  ✅ |   ✅  |   ✅   |        |          |
| Compacted topics                          |  ✅   |  ✅  |  ✅ |       |   ✅   |   ✅  |           |
| User defined properties producer/consumer |  ✅   |  ✅  |  ✅ |   ✅  |   ✅   |   ✅  |   ✅    |
| Reader hasMessageAvailable                |  ✅   |  ✅  |  ✅ |   ✅  |   ✅   |   ✅  |          |
| Hostname verification                     |  ✅   |  ✅  |  ✅ |   ✅  |   ✅   |   ✅  |          |
| Multi Hosts Service Url support           |  ✅   |      |      |       |        |        |            |
| Key_shared                                |  ✅   |  ✅  |  ✅ |   ✅  |        |   ✅  |      ✅      |
| key based batcher                         |  ✅   |  ✅  |      |       |   ✅  |        |         |
| Negative Acknowledge                      |  ✅   |  ✅  |  ✅ |   ✅  |        |   ✅  |          |
| Delayed Delivery Messages                 |  ✅   |   ✅ |      |   ✅  |   ✅  |   ✅  |         |
| Dead Letter Policy                        |  ✅   |      |      |   ✅    |        |        |   ✅   |
| Interceptors                              |  ✅   |      |      |       |        |        |         |
## In progress

This matrix keeps the features that are already developed (or under developing) in master, but not yet released.


| Feature                                   | Java | C++ | Go | Python | WebSocket |
|:------------------------------------------|:----:|:---:|:--:|:------:|:---------:|


