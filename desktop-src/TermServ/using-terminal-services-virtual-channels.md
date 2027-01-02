---
title: Using Remote Desktop Services virtual channels
description: Implement a third-party Remote Desktop Services extension with a dynamic virtual channel client plug-in and server application.
ms.assetid: 3b378071-ebd6-47b0-8a9c-3e671505011a
ms.tgt_platform: multiple
ms.topic: concept-article
ms.date: 05/31/2018
---

# Using Remote Desktop Services virtual channels

For new third-party virtual channel extensions, use [dynamic virtual channels](dynamic-virtual-channels.md) (DVC). A DVC extension consists of a client plug-in that listens for connections and a server application that opens a channel to the listener.

## Implement a DVC extension

1. Implement the client plug-in and callbacks described in [Writing a Client DVC Module](writing-a-client-dvc-component.md).
2. Register the plug-in as described in [DVC plug-in registration](dvc-plug-in-registration.md), and create a listener as described in [Starting a DVC Listener](starting-a-dvc-listener.md).
3. In the server application, open the listener's endpoint with [WTSVirtualChannelOpenEx](/windows/win32/api/wtsapi32/nf-wtsapi32-wtsvirtualchannelopenex), specifying **WTS_CHANNEL_OPTION_DYNAMIC**. See [DVC Server Module Example](dvc-server-component-example.md).
4. Implement data exchange and connection lifecycle handling, then test the extension with the clients and server versions you support.

For the implementation topics and samples, see [DVC Implementation Details](dvc-implementation-details.md). For an existing SVC extension, see [Migrating a third-party extension from SVC to DVC](dynamic-virtual-channels.md#migrating-a-third-party-extension-from-svc-to-dvc).

## Reference for existing SVC integrations

The following topics describe the static virtual channel (SVC) programming model. Use them when maintaining existing SVC integrations, rather than as the starting point for a new third-party extension.

<dl> <dt>

[Virtual Channel Server Application](virtual-channel-server-application.md)
</dt> <dd>

The server module of an application that uses virtual channels must be a user-mode application running in a client session on the Remote Desktop Session Host (RD Session Host) server. Note that you must provide a method to start the server application.

</dd> <dt>

[Virtual Channel Client DLL](virtual-channel-client-dll.md)
</dt> <dd>

The client of a static virtual channels application is a DLL that is loaded during the Remote Desktop Services initialization on the client computer. The DLL must be registered on the client computer.

</dd> <dt>

[Virtual Channel Client Registration](virtual-channel-client-registration.md)
</dt> <dd>

Registration of a client DLL for an existing SVC integration. For DVC extensions, use [DVC plug-in registration](dvc-plug-in-registration.md).

</dd> <dt>

[Remote Control Persistent Virtual Channels](remote-control-persistent-virtual-channels.md)
</dt> <dd>

A remote control persistent virtual channel is not closed when a remote control connects or disconnects for the session connected to the client. Data will continue to be transmitted and received through this channel.

</dd> </dl>

For existing SVC integrations using the Remote Desktop ActiveX control, see [Using the Remote Desktop ActiveX Control with Virtual Channels](using-the-remote-desktop-activex-control-with-virtual-channels.md). For loading a DVC plug-in through the control, see [DVC plug-in registration](dvc-plug-in-registration.md).
