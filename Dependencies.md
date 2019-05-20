Each node communicates with the other nodes by broadcasting messages. To receive messages from `Comm` nodes must implement the `OnReceive(m Message)` method.
````Go
Comm {
    Broadcast(m Message) 
}
````
Consensus proposals are different for each application, however, they are all batches of clients' requests and they may contain metadata. The `Assembler` builds an application specific `Proposal` that the leader will later propose for consensus.
````Go
Assembler {
    AssembleProposal(metadata []byte, requests [][]byte) (nextProp Proposal, remainder [][]byte)
}
````
Each node must store some information on disk. 
````Go
Storage {
    ...
}
````
To support different types of signatures, this library is dependent on a `Signer`.
````Go
Signer {
    Sign([]byte) []byte
}
````
A `Verifier` is used to validate the proposals suggested by a leader and to verify signatures.
````Go
Verifier {
    VerifyProposal(val []byte) error
    VerifyRequest(val []byte) error
    VerifyConsenterSig(signer uint, signature []byte, m []byte) error
}
````