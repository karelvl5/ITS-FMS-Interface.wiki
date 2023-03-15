
# hoofdstuk 
In the following section, several sequence diagrams will be shown to indicate the actors and operations that need to be performed in several example use-cases. The first set of sequence diagrams will contain more general setup/onboarding sequences followed by more use-case specific sequence diagrams. For each of the diagrams, we assume that the Pre-Shared API key and URL have been already provided to the FMS provider.

## ook een hoofdstuk

```mermaid
sequenceDiagram
participant OBU as OBU Device
participant FMS as FMS Back Office
participant CSP as CSP Backend

OBU->>+FMS: starting new trip
note left of OBU: [previous trip active]
FMS ->>+CSP: PUT /api/v5/events (uuid: old_trip,status: canceled/completed)
CSP ->>+CSP: Update state of previous trip to canceled/compled
CSP ->>+CSP: Cancel tracking of route
CSP->>+FMS: OK
FMS->>+CSP: PUT /api/v5/events (uuid:new_trip,status:inTransit)
CSP->>+CSP: Update state of new trip to inTransit
CSP->>+CSP: Fetch associated route
CSP->>+CSP: Start tracking of vehicle on route

note over OBU,CSP: Regular position flow
```