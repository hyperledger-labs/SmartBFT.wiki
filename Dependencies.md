````Go
Comm {
    Broadcast(m protobuf) 
}

Assembler {
    AssembleProposal(metadata []byte, requests [][]byte) Proposal
}

Storage {
    ...
}

Signer {
    Sign([]byte) []byte
}

Verifier {
    VerifyProposal(val []byte)
    VerifySig(signer uint, signature []byte, m []byte)
}
````