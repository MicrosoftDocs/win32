---
title: DirectX Graphics Articles
description: Find current Windows graphics guidance for Direct3D, WARP, HDR, and display changes, with separate resources for legacy compatibility.
ms.assetid: 22178507-9a3b-49b1-a3db-851001a32e8e
ms.topic: reference
ms.date: 12/07/2026
---

# DirectX Graphics Articles

## Purpose

This section contains technical articles about Windows graphics, including Windows Advanced Rasterization Platform (WARP), Microsoft DirectX Graphics Infrastructure (DXGI), display changes in games, and high dynamic range (HDR) rendering. It also includes historical guidance for maintaining applications that use older graphics APIs.

For more information about Direct3D, see [Direct3D](/windows/desktop/direct3d).

## Developer audience

These technical articles are for DirectX graphics application developers.

<span id="in-this-section"></span>

## Current development guidance

| Topic | Description |
|-|-|
| [What is Direct3D 12?](../direct3d12/what-is-directx-12-.md) | Explains Direct3D 12 and considerations for choosing between Direct3D 11 and Direct3D 12. |
| [Direct3D 11 graphics](../direct3d11/atoc-dx-graphics-direct3d-11.md) | Provides Direct3D 11 programming guidance and reference links. |
| [For best performance, use DXGI flip model](../direct3ddxgi/for-best-performance--use-dxgi-flip-model.md) | Explains presentation choices, windowed flip-model performance, and rendering-resolution independence. |
| [WARP guide](directx-warp.md) | Describes software rendering, fallback, diagnostics, and WARP deployment. |
| [Handling display changes in Windows games](handle-display-changes-in-games.md) | Recommends practices for keeping a game playable through docking, monitor changes, and changes to HDR and display capabilities. |
| [Use DirectX with Advanced Color on high/standard dynamic range displays](high-dynamic-range.md) | Explains HDR and SDR Advanced Color rendering, display capabilities, tone mapping, and reference white levels. |
| [Render by using a Direct2D device context](../Direct2D/devices-and-device-contexts.md) | Shows how to use Direct2D with a Direct3D 11 device. |

## Legacy graphics and compatibility

These articles preserve older API behavior, migration scenarios, and platform history. Their version-specific procedures aren't general recommendations for new applications.

| Topic | Scope |
|-|-|
| [Direct3D 9Ex improvements](direct3d-9ex-improvements.md) | Maintaining Direct3D 9Ex applications that use flip-model presentation and present statistics. |
| [Surface sharing between Windows graphics APIs](surface-sharing-between-windows-graphics-apis.md) | Older surface-sharing and Direct3D 9Ex interoperability scenarios. |
| [Graphics APIs in earlier versions of Windows](graphics-apis-in-windows-vista.md) | Historical graphics architecture and API comparisons. |
| [Direct3D 11 deployment for game developers](direct3d11-deployment.md) | Historical platform-update installation procedures, not current Windows deployment steps. |
| [DXGI guidance for porting Direct3D 9 applications](dxgi-best-practices.md) | Migration, windowing, and threading considerations for existing Direct3D 9 applications. |
