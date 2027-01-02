---
title: Dynamic Virtual Channels
description: Use dynamic virtual channels for new third-party Remote Desktop Services extensions and migrate existing static virtual channel integrations.
ms.assetid: bddf0048-482d-40f3-a973-9d7bc15be8fa
ms.tgt_platform: multiple
ms.topic: reference
ms.date: 05/31/2018
---

# Dynamic Virtual Channels

Use dynamic virtual channel (DVC) APIs for new third-party extensions that communicate between the client and server of a Remote Desktop Services connection.

Dynamic virtual channel (DVC) APIs extend the existing virtual channel APIs for Remote Desktop Services, known as static virtual channel (SVC) APIs. DVC APIs address several limitations that existed in SVC APIs between the client and server, such as:

-   A limited number of channels
-   Packet reconstruction

DVC APIs will help you to implement modules on the server and client side of a Remote Desktop Services connection that communicate with each other.

Like many other client/server architectures, a connection is established based on a commonly agreed upon piece of data, referred to as an endpoint. A similar example is TCP/IP, where an endpoint is established through a combination of server IP address and the port name. Another example is named pipes, where an endpoint is a combination of the server name and the pipe name. In a Remote Desktop Services connection there are only two sides involved. Therefore, the endpoint consists of a simple arbitrary string that uniquely identifies the connection. Much like TCP/IP and named pipes, multiple connections can initiate from the same endpoint name. In that sense, connections do not have names; just a listener that waits for incoming requests on the endpoint.

The DVC APIs consist of the following:

-   Client APIs

    These APIs are available in the Remote Desktop Connection (RDC) client as a plug-in. The client side is in passive mode, where it listens for incoming connections but does not actively establish a connection.

-   Server APIs

    These APIs actively initiate the connection.

For information about how to write a dynamic virtual channel (DVC) module, see [DVC Implementation Details](dvc-implementation-details.md).

## Migrating a third-party extension from SVC to DVC

Migration requires changes to both the client and server modules; changing only the server's channel-open flags is not sufficient.

| Area | DVC implementation |
| --- | --- |
| Client plug-in | Implement [IWTSPlugin](/windows/win32/api/tsvirtualchannels/nn-tsvirtualchannels-iwtsplugin), rather than using the SVC client entry-point and callback model. See [Writing a Client DVC Module](writing-a-client-dvc-component.md). |
| Plug-in loading | Follow [DVC plug-in registration](dvc-plug-in-registration.md). Supported loading methods include a COM class identifier, a DLL with a class identifier, or a DLL that exports **VirtualChannelGetInstance**. Do not assume that an existing SVC DLL registration alone makes the DLL a DVC plug-in. |
| Channel establishment | Create a named client listener using [IWTSVirtualChannelManager::CreateListener](/windows/win32/api/tsvirtualchannels/nf-tsvirtualchannels-iwtsvirtualchannelmanager-createlistener), and implement the listener and channel callbacks. See [Starting a DVC Listener](starting-a-dvc-listener.md). |
| Server channel open | Call [WTSVirtualChannelOpenEx](/windows/win32/api/wtsapi32/nf-wtsapi32-wtsvirtualchannelopenex) with the listener's endpoint name and **WTS_CHANNEL_OPTION_DYNAMIC**. Passing zero for the flags opens an SVC, not a DVC. |
| Data exchange | Use **IWTSVirtualChannel** on the client. A server DVC handle can use **WTSVirtualChannelRead**, **WTSVirtualChannelWrite**, **WTSVirtualChannelQuery**, and **WTSVirtualChannelClose**. See the [DVC Client Plug-in Example](dvc-client-plug-in-example.md) and [DVC Server Module Example](dvc-server-component-example.md). |

Preserve your application protocol's validation and framing requirements when adapting data handling. Test connection establishment, payload sizes and fragmentation, concurrent channels, disconnect/reconnect, and cleanup. Verify DVC support and plug-in loading on every client and server combination your extension supports, including any Remote Desktop ActiveX hosts.

This guidance is for third-party extensions. It does not describe changes to built-in RDP channels or deprecate APIs shared by SVC and DVC.
