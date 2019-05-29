# Byzantine Fault-Tolerant Replicated State Machine Library

Our design in based on the [BFT-SMaRt paper](http://www.di.fc.ul.pt/~bessani/publications/edcc12-modsmart.pdf) and the [PBFT paper](http://pmg.csail.mit.edu/papers/osdi99.pdf).

This is a simple BFT SMR implementation, however it is generic enough to serve many applications (e.g., blockchain).
There are a few points in the execution where the library turns to the application to get feedback, for instance at the time of proposal creation, and the validation of clients' requests.
Some of the heavy lifting is left to the application or other dependencies of this library, for example, communication, storage, and replication.

In order to understand our design you are encouraged to start off by first visiting our [basic design page](https://github.com/SmartBFT-Go/consensus/wiki/Basic-design) and then proceeding with the rest of the pages.
