TODO

For now, see https://github.com/jagoly/SourceSinkPushPull/blob/main/README.md

### Train limit

![image](https://github.com/user-attachments/assets/ca7e835e-be9c-4f83-a0dc-2adc4391fcb1)

This mostly works the same way as the train limit on a vanilla train stop. When a station has this many trains waiting at or heading to it, no new trains will be sent to it.

One detail about the way this works in SSPP that may not be obvious is how this interacts with modes (priority). A higher priority station that does not have it's demand satisfied (meaning it can still supply or receive a delivery) will reserve trains even if it is at it's train limit and the trains could otherwise be sent to a lower priority station.

For example, say you have Requester A, which requests stone with mode 5 (Pull), and Requester B, which requests stone with mode 2 (Sink). Requester A is currently at it's train limit because it is still unloading other trains. Requester A still has a stone deficit. Requester B is empty. In this case, a train will be dispatched to a provider, and once that train has picked up the stone, it will wait at the provider until Requester A drops below it's train limit.