# Sequence diagram

![diagram](https://i.imgur.com/NoPEN2i.png)

```
title Symbiotique

participant Devices
participant Identity
participant Broker

Devices->Identity: Ask connection and scope with credentials
Identity-->Devices: Return a token with the scopes

Devices->Broker: Connect(Token)
Broker->Identity: Check the token
Identity-->Broker: The Token is validated or invalidated and store it
Broker->Devices: Accept/Reject connection
```
Build with [https://sequencediagram.org/](https://sequencediagram.org/)