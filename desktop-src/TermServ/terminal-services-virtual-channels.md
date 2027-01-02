---
title: Remote Desktop Services virtual channels
description: Use dynamic virtual channels to implement third-party extensions that communicate over a Remote Desktop Services connection.
ms.assetid: f7bdebec-ecc3-4f28-9327-f0d2f169c142
ms.tgt_platform: multiple
ms.topic: reference
ms.date: 05/31/2018
---

# Remote Desktop Services virtual channels

*Virtual channels* are software extensions that can be used to add functional enhancements to a Remote Desktop Services application. Examples of functional enhancements might include: support for special types of hardware, audio, or other additions to the core functionality provided by the Remote Desktop Services [Remote Desktop Protocol](remote-desktop-protocol.md) (RDP). The RDP protocol provides multiplexed management of multiple virtual channels.

For new third-party extensions, use [dynamic virtual channels](dynamic-virtual-channels.md) (DVC). DVC APIs provide a client plug-in and listener model and allow a server application to establish channels during a Remote Desktop Services connection. They address limitations of static virtual channels (SVC), including the limited number of channels.

To get started, see [DVC Implementation Details](dvc-implementation-details.md). If you maintain an existing SVC extension, see [Migrating a third-party extension from SVC to DVC](dynamic-virtual-channels.md#migrating-a-third-party-extension-from-svc-to-dvc).

## In this section

<dl> <dt>

[Dynamic Virtual Channels](dynamic-virtual-channels.md)
</dt> <dd>

Overview of the recommended virtual channel APIs for new third-party extensions, with guidance for migrating existing SVC extensions.

</dd> <dt>

[Using Remote Desktop Services virtual channels](using-terminal-services-virtual-channels.md)
</dt> <dd>

Implementation entry points for DVC extensions and reference material for existing SVC integrations.

</dd> <dt>

[Dynamic virtual channels reference](dynamic-virtual-channels-reference.md)
</dt> <dd>

Dynamic virtual channel (DVC) client interfaces are supported by Remote Desktop Services.

</dd> <dt>

[Graphics virtual channels reference](graphics-virtual-channels-reference.md)
</dt> <dd>

The graphics virtual channels reference contains programming elements that enable you to create a virtual graphics channel.

</dd> </dl>

A virtual channel application has two parts, a client module and a server module. The server module is an executable program running on the Remote Desktop Session Host (RD Session Host) server. For a DVC extension, the client module implements [IWTSPlugin](/windows/win32/api/tsvirtualchannels/nn-tsvirtualchannels-iwtsplugin) and is loaded by the Remote Desktop Connection (RDC) client. See [Writing a Client DVC Module](writing-a-client-dvc-component.md) and [DVC plug-in registration](dvc-plug-in-registration.md).

Virtual channels can add functional enhancements to a Remote Desktop Connection (RDC) client, independent of the RDP protocol. With virtual channel support, new features can be added without having to update the client or server software, or the RDP protocol.

Four major classes of users of virtual channels have been identified:

-   General kernel-mode drivers, such as serial or printer drivers.
-   File system redirection (this is just a special case of a general kernel-mode driver).
-   User mode applications, for example remote cut-and-paste.
-   Audio devices.

The recommendation to use DVC for new third-party extensions does not describe changes to built-in RDP channels.

For existing SVC integrations that use the Remote Desktop Microsoft ActiveX control, see [Scriptable Virtual Channels](scriptable-virtual-channels.md) and [Using the Remote Desktop ActiveX Control with Virtual Channels](using-the-remote-desktop-activex-control-with-virtual-channels.md). For DVC plug-in loading through the ActiveX control, see [DVC plug-in registration](dvc-plug-in-registration.md).
