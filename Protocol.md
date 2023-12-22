
# Protocol description

This page goes over the protocols for 

```mermaidjs
sequenceDiagram
    Client -->> Server: (start tcp)
    Server ->> Client: {"type":"Request"}
    Client ->> Server: {"type":"Info"}
    Server ->> Client: {"type":"GotInfo", "server_name":"<UNKNOWN>", "server_owner":"<UNKNOWN>"}
    Server -->> Client: (stop tcp)
```