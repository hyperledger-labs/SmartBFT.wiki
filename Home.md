
This is a simple BFT SMR implementation, however it is generic enough to serve many applications (e.g., blockchain).
This is accomplished by having a few points in the execution where the library turns to the application to get feedback, for instance at the time of proposal creation, and the validation of clients' requests.
Moreover, some of the heavy lifting is left to the application or other dependencies of this library, for example, communication, storage, and replication.
The algorithm we implement is based on the [BFT-SMaRt paper](http://www.di.fc.ul.pt/~bessani/publications/edcc12-modsmart.pdf) and the [PBFT paper](http://pmg.csail.mit.edu/papers/osdi99.pdf).

In order to understand our design you are encouraged to start off by first visiting our [high level perspective page](https://github.com/SmartBFT-Go/consensus/wiki/High-level-perspective) and then proceeding with the rest of the pages.

The basic algorithm is mostly explained [here](https://github.com/SmartBFT-Go/consensus/wiki/Algorithm).

Project work status can be seen [here](https://github.com/orgs/SmartBFT-Go/projects/1?fullscreen=true).
