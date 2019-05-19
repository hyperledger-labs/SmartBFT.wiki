````Go
Proposal {
    Payload []byte
    Header []byte
    Metadata []byte	
}

Consensus {
    ViewBuilder
    View
    ViewChanged(id int)
}


ViewBuilder {
    BuildView(id int, members []int, d Decider, vc ViewChanger) View
}

View {
    Propose(p Proposal) 
    OnReceive(m Message)
    Abort()
}

Decider {
    Decide(p Proposal, signatures []Signature)
}

ViewChanger {
    ChangeView(id int, members []int)
}

Signature {
    Id uint64
    Value []byte
}

````