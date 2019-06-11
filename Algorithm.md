The normal execution path is primarily derived from the [PBFT paper](http://pmg.csail.mit.edu/papers/osdi99.pdf).
As in the paper, we assume that the system model is an asynchronous distributed system where nodes are connected by a network. 
The network may fail to deliver messages, delay them, duplicate them, or deliver them out of order.
We use a Byzantine failure model, i.e., faulty nodes may behave arbitrarily.
The algorithm is used to implement a deterministic replicated service with a state. 
Clients issue requests to the replicated service and wait for a reply. 
The replicated service is implemented by `n` replicas (nodes). 
The algorithm provides both safety and liveness assuming no more than <img src="https://latex.codecogs.com/svg.latex?\Large&space;\floor{\frac{n-1}{3}}" title="\Large \floor{\frac{n-1}{3}}" /> replicas are faulty.
<img src="https://latex.codecogs.com/svg.latex?\Large&space;x=\frac{-b\pm\sqrt{b^2-4ac}}{2a}" title="\Large x=\frac{-b\pm\sqrt{b^2-4ac}}{2a}" />
The next figure 

```
Here is some code
```