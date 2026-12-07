---
title: "Handling display changes in Windows games"
description: Display changes in Windows games can affect rendering, color, and UI. Follow best practices for docking, monitor changes, and HDR transitions.
ms.topic: best-practice
ms.date: 12/07/2026
ai-usage: ai-assisted
#customer intent: As a Windows game developer, I want recommendations for handling display changes so that players can continue gameplay without restarting.
---

# Handling display changes in Windows games

Players can dock a handheld to a TV, move a game to another monitor, or change display settings during gameplay. Design your game to adapt without requiring a restart or losing the player's session. Don't assume that the display or its capabilities stay the same after startup.

This article describes recommended practices for DirectX games on Windows. Evaluate each recommendation against your game's rendering API and presentation requirements. If you use a game engine, use its supported display-change and rendering-resource lifecycle mechanisms.

## Keep rendering and presentation separate

Prefer a borderless window with a flip-model swap chain where appropriate. Let players choose an internal rendering resolution independently of the display resolution. Avoid changing the display's resolution, refresh rate, or color mode just to match a rendering resolution or frame-rate target.

For presentation tradeoffs and implementation requirements, see [For best performance, use DXGI flip model](../direct3ddxgi/for-best-performance--use-dxgi-flip-model.md).

## Refresh display-dependent state

Query the current display state when you initialize graphics. When the window moves or resizes, the display configuration changes, or color capabilities change, refresh the state your rendering path depends on. A docking event isn't the only reason to do this.

### Current display and capabilities

Re-query the current display's capabilities rather than relying on the output selected at startup. Follow the output-discovery and capability-change guidance in [Handling dynamic display capabilities](high-dynamic-range.md#handling-dynamic-display-capabilities).

### Presentation resources

Check window bounds, presentation dimensions, and refresh-rate assumptions. Resize or recreate affected resources as needed, following your rendering API's synchronization requirements. For DXGI, release back-buffer references before calling [`IDXGISwapChain::ResizeBuffers`](/windows/win32/api/dxgi/nf-dxgi-idxgiswapchain-resizebuffers).

### Color and luminance

Re-evaluate the active HDR or SDR state, output format, color space, and the luminance and SDR white-level information your rendering path uses. Update tone mapping and UI brightness as needed. Respect the player's Windows HDR settings, and support SDR when HDR isn't active.

Don't limit color updates to monitor changes. On supported hardware, brightness adjustments can change relevant luminance information while the game stays on the same display. Use display capability-change notifications, and then re-query the display's luminance and SDR white-level information.

### Usable presentation

Keep menus and controls visible and accessible on the current display. Re-evaluate frame pacing when presentation timing changes, and preserve the player's progress and settings.

## Test transitions during gameplay

Test on physical hardware, in both gameplay and menus. Use displays with different resolutions, refresh rates, scaling settings, and HDR capabilities.

| Scenario | What to verify |
|---|---|
| Dock a handheld to a TV or monitor, then undock it | Presentation dimensions, frame pacing, color, and UI adapt in both directions without restarting the game. |
| Move the game between monitors | Display-dependent state follows the current monitor; text and controls remain visible and usable. |
| Disconnect the active display, then reconnect it | The game remains playable on an available display, without a crash, hang, or persistent black screen. |
| Enable or disable HDR in Windows | Rendering uses the active color configuration without stale tone mapping or incorrect UI brightness. |
| Adjust brightness on a supported built-in HDR display | Rendering responds to reported luminance changes; gameplay and UI remain readable. |

Repeat relevant transitions with an overlay open. Inspect the displayed image as well as logs: successful API calls alone don't confirm correct presentation.

For failures, record the game build, Windows and graphics-driver versions, hardware and displays, initial and final display settings, reproduction steps, logs, and visual evidence.

## Next steps

- Review presentation tradeoffs and implementation requirements in [For best performance, use DXGI flip model](../direct3ddxgi/for-best-performance--use-dxgi-flip-model.md).
- Implement output discovery and capability updates by following [Handling dynamic display capabilities](high-dynamic-range.md#handling-dynamic-display-capabilities).
- Review resource-release and synchronization requirements for [`IDXGISwapChain::ResizeBuffers`](/windows/win32/api/dxgi/nf-dxgi-idxgiswapchain-resizebuffers).
