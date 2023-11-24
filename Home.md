```mermaid
%% Generated with Stately Studio
stateDiagram-v2
  state "Conversation\n\nCommunication Channel" as Conversation {
    [*] --> Conversation.Pending
    Conversation.Pending --> Conversation.Active : Started\nif [All Required Participants Accept or Reject]
    Conversation.Active --> Conversation.Finished : Stopped\nif [The second last Participant exits]
    Conversation.Pending --> Conversation.Pending : Participant Added\nif [Participant Invited and Not In Conversation]
    Conversation.Pending --> Conversation.Finished : Stopped\nif [All Required Participants Reject]
    state "Pending" as Conversation.Pending
    state "Active" as Conversation.Active
    state "Finished" as Conversation.Finished
  }
```