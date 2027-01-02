---
title: DVC Implementation Details
description: Implement the client plug-in and server application for a dynamic virtual channel extension.
ms.assetid: 338556d9-e9a7-4926-a09c-8e2ce1627467
ms.tgt_platform: multiple
ms.topic: reference
ms.date: 05/31/2018
---

# DVC Implementation Details

This section describes how to implement the client plug-in and server application for a dynamic virtual channel (DVC) extension. Use this programming model for new third-party virtual channel extensions.

The client plug-in creates a listener and handles incoming connections. The server application opens a channel with [WTSVirtualChannelOpenEx](/windows/win32/api/wtsapi32/nf-wtsapi32-wtsvirtualchannelopenex), specifying **WTS_CHANNEL_OPTION_DYNAMIC** and the listener's endpoint name. See [DVC Server Module Example](dvc-server-component-example.md) for the server implementation.

If you are updating an existing static virtual channel extension, see [Migrating a third-party extension from SVC to DVC](dynamic-virtual-channels.md#migrating-a-third-party-extension-from-svc-to-dvc).

## In this section

<dl> <dt>

[Writing a Client DVC Module](writing-a-client-dvc-component.md)
</dt> <dd>

To write a dynamic virtual channel (DVC) client module, you must first implement and register a Remote Desktop Connection (RDC) client plug-in.

</dd> <dt>

[DVC plug-in registration](dvc-plug-in-registration.md)
</dt> <dd>

Describes syntax for the dynamic virtual channel (DVC) plug-in entry for the Remote Desktop Connection (RDC) client.

</dd> <dt>

[Starting a DVC Listener](starting-a-dvc-listener.md)
</dt> <dd>

To establish a successful connection between two dynamic virtual channel (DVC) modules that are running on the Remote Desktop Connection (RDC) client and server, a DVC listener must be running and in a listening state.

</dd> <dt>

[Accepting a Connection](accepting-a-connection.md)
</dt> <dd>

The server requests a connection to the client listener, which accepts or rejects it.

</dd> <dt>

[Writing Data by Using a DVC Channel](writing-data-by-using-a-dvc-channel.md)
</dt> <dd>

Writing channel data by using a dynamic virtual channel (DVC) is symmetric for both the Remote Desktop Session Host (RD Session Host) server and the client.

</dd> <dt>

[Testing and Debugging](testing-and-debugging.md)
</dt> <dd>

There is an "echo" listener that is implemented by the Remote Desktop Connection (RDC) client, which is always present and listening for incoming connections.

</dd> <dt>

[DVC Client Plug-in Example](dvc-client-plug-in-example.md)
</dt> <dd>

C++ code sample that shows how to create a Remote Desktop Connection (RDC) client dynamic virtual channel (DVC) plug-in.

</dd> <dt>

[DVC Server Module Example](dvc-server-component-example.md)
</dt> <dd>

C++ code sample that shows how to create the server-side dynamic virtual channel (DVC) module.

</dd> </dl>
