<img src="img/fn-icon.png" alt="Pomfort" width="77" align="right" >

# OpenFX for Livegrade

![Standard](img/openfx-version-badge.svg)
![Rendering](img/metal-badge.svg)

OpenFX is the established, vendor-neutral plugin standard for image effects under the Academy Software Foundation. Livegrade Frontier hosts OpenFX image effect plugins as nodes in its look pipeline and applies them to **live camera signals in real time**, on film sets and in live productions, for one or several video streams simultaneously. Third-party effects such as film emulation, halation, diffusion or texture become part of the live grade, next to Pomfort's own grading and effect nodes.

Compatible with:
* Livegrade Frontier

The current Livegrade Frontier download and the full user documentation, including how OpenFX plugins are applied in the user interface, are available in the [Pomfort Account](https://account.pomfort.com).

## Introduction

This is the technical documentation for **plugin developers**: what Livegrade's OpenFX host offers, and what a plugin has to declare to work in it.

> [!NOTE]
> The OpenFX effect node is part of **Livegrade Frontier**. The regular Livegrade edition does not host OpenFX plugins yet.

* Livegrade implements a host for the OpenFX **Image Effect** plugin API (`kOfxImageEffectPluginApi`), supporting version 1.5 or newer of the standard.
* It is a **GPU-only, Metal-only** host: images are handed over as Metal textures, never as CPU buffers, and rendering happens on the Metal command queue the host provides. A plugin therefore has to declare [Metal textures and coordinates](#metal-textures-and-coordinates-required) to be usable at all, and it has to support `kOfxImageEffectContextFilter` with RGBA source/output clips ([Filter context and RGBA](#filter-context-and-rgba-required)).
* Optionally it declares [Rendering without spatial awareness](#rendering-without-spatial-awareness-optional), which lets its effect be included when a look is baked into a LUT.

Everything else about the host is announced through the OpenFX API and can be read at runtime: contexts, components, pixel depths, the suites it provides, the actions it issues and their arguments.

### The live use case

OpenFX plugins are usually written for applications that render a timeline: frames are produced ahead of time, cached, and re-rendered when something changes. Livegrade instead applies looks to **live video signals**: the picture coming out of the camera while it is being shot on a film set, or while a live production is on air. A plugin in the node chain renders every incoming frame at signal frame rate, for the viewer and for the SDI outputs. There is no pre-render and no cache. A plugin that does not keep up causes dropped frames in the live signal rather than a longer export.

This has two consequences for plugin design:

* **One plugin instance per video stream.** Livegrade can process several streams at the same time, each with its own node chain and its own parameter values. The same plugin is instantiated several times and renders concurrently on different images, so instances must not share mutable state and per-instance GPU resources should be sized accordingly ([Render thread safety](#render-thread-safety)).
* **Parameters change while rendering runs.** Parameter edits reach the plugin as `instanceChanged` between renders, and the result is expected on the live picture immediately. Expensive setup work triggered by such an edit becomes visible as an interruption in the signal.

Besides the live path, the same plugin also renders stills. A plugin that declares `kOfxImageEffectPropNoSpatialAwareness` additionally renders LUTs, which is how a look reaches LUT boxes, cameras and other LUT processing devices ([Rendering without spatial awareness](#rendering-without-spatial-awareness-optional)).

### Host capabilities

* The **Filter** context (one source clip, one output clip), RGBA
* Metal texture rendering on the command queue passed with the render action. Textures use the OpenFX bottom-left origin ([Metal textures and coordinates](#metal-textures-and-coordinates-required))
* Region of interest / region of definition negotiation
* Parameters, parameter groups, and the `instanceChanged` cascade
* Several instances of the same plugin, rendering different live streams in parallel

Not supported:

* Contexts other than Filter (no generators, transitions, paint, retimers)
* CPU, OpenGL, OpenCL and CUDA rendering
* Components other than RGBA, multiple clip depths or pixel aspect ratios
* Parameter animation and keyframes, custom interacts and overlays, parametric parameters, parameter pages
* Tiled rendering and temporal clip access: a plugin only ever sees the frame it is asked to render
* Clip changes: the host issues no `kOfxActionInstanceChanged` with `kOfxTypeClip`. A plugin's
  clip is RGBA for the instance's whole life, so there is nothing to announce — but note that
  the OpenFX SDK samples most plugins start from set clip-derived state in `changedClip` as well
  as in the constructor — `setEnabledness()` in Resolve's Gain sample. Establish such state in
  `createInstance` and keep it current from `changedParam`; a plugin that relies on `changedClip`
  alone comes up in a state this host will never correct. The example here implements no
  `changedClip` for that reason.

### Installation and discovery

Plugins are ordinary OpenFX bundles (`<name>.ofx.bundle`), discovered in `~/Library/OFX/Plugins` and `/Library/OFX/Plugins`. The user directory is scanned first and shadows a plugin of the same identifier in the system directory. A bundle outside these locations can be loaded explicitly from the node's plugin menu (**Load…**); **Rescan** picks up plugins installed while Livegrade is running. The bundle's binary is loaded dynamically and has to contain native Apple silicon (`arm64`) code. Only the first plugin of a bundle is used.

A look stores which plugin was used and the parameter values, not the plugin itself. Where the plugin is missing, the node passes the image through unchanged and keeps the stored values, so the look survives the round trip and works again once the plugin is installed.

## Example plugin and recommendations for writing plugins

[`examples/MetalTextureGain`](examples/MetalTextureGain) contains a complete, buildable plugin covering Metal textures, the Filter context and the spatial-free variant. It is an example implementation of the requirements described below, and the fastest way to see a working plugin in Livegrade.

Its [README](examples/MetalTextureGain/README) also documents how a plugin should be written for a host that renders a live signal:

* [Recommendations for writing custom plugins](examples/MetalTextureGain/README.md#recommendations-for-writing-custom-plugins): where image processing belongs, why CPU pixel paths are unsuitable, and how descriptive code and kernel code are separated
* [The Metal texture extension](examples/MetalTextureGain/README.md#the-metal-texture-extension): the extension header and the support library additions a plugin needs for Metal texture handover
* [Build and installation](examples/MetalTextureGain/README.md#build-and-installation): Makefile and Xcode project setup, and how to verify the coordinate convention and the spatial-free render in Livegrade

## Requirements for plugins

### Metal textures and coordinates (required)

Livegrade hands over images as Metal textures. The plugin must declare this capability on its **plugin descriptor**, during the `kOfxActionDescribe` action:

```c
gPropertySuite->propSetString(effectProps,
                              kOfxImageEffectPropMetalTextureSupported, 0, "true");
```

`kOfxImageEffectPropMetalTextureSupported` is an OpenFX extension (proposed by Video Village) that adds `MTLTexture` handover as a capability of its own, next to the `MTLBuffer` handover of OpenFX 1.5 (`kOfxImageEffectPropMetalRenderSupported`):

```c
#define kOfxImageEffectPropMetalTextureSupported "OfxImageEffectPropMetalTextureSupported"
#define kOfxImageEffectPropMetalTextureEnabled   "OfxImageEffectPropMetalTextureEnabled"
```

The two capabilities are independent. A plugin may declare buffers, textures, both or neither, and the host picks one of the declared paths per render. The properties are proposed for inclusion in the OpenFX standard (standard change proposal #NNN in [AcademySoftwareFoundation/openfx](https://github.com/AcademySoftwareFoundation/openfx)); the definitions in [`include/ofxMetalTexture.h`](include/ofxMetalTexture.h) match that proposal.

A plugin that does not declare `kOfxImageEffectPropMetalTextureSupported` **cannot be used**: the node reports that the plugin does not support Metal texture handover and fails to load without images being processed. Livegrade does not require `kOfxImageEffectPropMetalRenderSupported`; a plugin that renders with textures only declares that property as `"false"`. On its own descriptor the host declares both Metal properties as `"true"` and the OpenGL, OpenCL and CUDA ones as `"false"`, which allows a plugin to verify the render path before declaring its own capabilities.

For a plugin that also runs in other hosts, Metal texture handover is normally an **additional** render path rather than a replacement. Hosts that do not know the extension ignore the property and keep handing over images the way they already do (as `MTLBuffer`, or through the CPU, CUDA or OpenCL paths) and the plugin selects its path per render from the `…Enabled` properties in the render in-args. A plugin that declares only texture support appears to such hosts as a plugin without Metal support. Declaring `kOfxImageEffectPropMetalTextureSupported` therefore adds Livegrade support without affecting where the plugin already works.

In the render actions the host sets `kOfxImageEffectPropMetalTextureEnabled` to `1` and `kOfxImageEffectPropMetalEnabled` to `0`; the two are never set together. `kOfxImagePropData` of both the source and the output image is then an `id<MTLTexture>` (bottom-left origin, see below), and `kOfxImageEffectPropMetalCommandQueue` in the render in-args is the `id<MTLCommandQueue>` to encode onto. The plugin owns neither texture: it must not release them, and it must not assume the same textures are used for the next render.

While Metal places a texture's origin at the top left, OpenFX places an image's origin at the bottom left, with y increasing upwards. The textures Livegrade passes follow the **OpenFX convention**: their origin is the bottom left, consistent with `kOfxImagePropBounds`, `kOfxImagePropRegionOfDefinition`, the regions of interest and the render window. A plugin therefore works in OpenFX coordinates throughout and never has to flip anything.

> [!NOTE]
> `kOfxImageEffectPropPixelDepth` and `kOfxImageEffectPropComponents` describe the texture: `kOfxBitDepthHalf` with `kOfxImageComponentRGBA` for an `MTLPixelFormatRGBA16Float` texture, `kOfxBitDepthFloat` for `MTLPixelFormatRGBA32Float`. Livegrade renders half-float by default and declares the depth per image, so a plugin that supports both depths can size its kernels from the declared depth as it does in other hosts. Livegrade Frontier up to and including 7.2.2 declared `kOfxBitDepthFloat` for every texture; a plugin that has to run in those still has to read the format off the `MTLTexture`. `kOfxImagePropRowBytes` has no meaning for a texture and is reported as `0`.

> [!IMPORTANT]
> The declared depth matches the texture **only if the plugin lists that depth** in `kOfxImageEffectPropSupportedPixelDepths`. For a plugin that declares `kOfxBitDepthFloat` alone, Livegrade applies a **deprecated workaround**: the plugin is still handed an `MTLPixelFormatRGBA16Float` texture, declared as `kOfxBitDepthFloat`, because the host does not convert. A plugin relying on the workaround has to read `pixelFormat` off the `MTLTexture` and treat it as authoritative.
>
> The workaround exists so that plugins declaring float alone keep rendering, and it may be removed: a future version of Livegrade might hand a plugin only textures of a depth it declared, which for such a plugin would mean a conversion to and from full float around every render. We recommend declaring `kOfxBitDepthHalf` and rendering into the half-float textures directly, which does not depend on the workaround and keeps a plugin at full performance either way.

### Filter context and RGBA (required)

The host describes the plugin in the **Filter** context only, and offers exactly two clips:

* `"Source"`: the image coming from the previous node
* `"Output"`: the image the plugin writes

Both clips have to declare support for `kOfxImageComponentRGBA` in `kOfxImageEffectPropSupportedComponents` during `kOfxImageEffectActionDescribeInContext`. A plugin that defines a different set of clips, or clips that do not support RGBA, cannot be instantiated.

### Rendering without spatial awareness (optional)

Livegrade can bake a look into a 3D LUT for LUT boxes in a live signal chain, for cameras and monitoring paths, and for on-set deliverables. A spatial effect (a blur, a glow, grain that depends on pixel position) cannot be expressed as a LUT, so by default a node hosting an OpenFX plugin is **excluded from LUT creation**: it renders in the viewer and on SDI, but is left out when a LUT is generated.

A plugin that can render *without spatial awareness*, either inherently or by disabling its spatial parts on request, can opt in by declaring this on its plugin descriptor (`kOfxActionDescribe`):

```c
gPropertySuite->propSetString(effectProps,
                              kOfxImageEffectPropNoSpatialAwareness, 0, "true");
```

The property was added in OpenFX 1.5.1 and is part of the standard. When a plugin declares it, Livegrade includes the node in LUT creation and signals the spatial-free render by setting the same property to `"true"` in the in-args of `kOfxImageEffectActionBeginSequenceRender`, `kOfxImageEffectActionEndSequenceRender` and `kOfxImageEffectActionRender`. The plugin is then expected to disable every effect that depends on the position of a pixel, so that the same input color always produces the same output color. The host trusts that declaration and does not verify the behavior.

Spatial-free rendering uses **separate instances**, created with the flag set for the whole sequence, so a node renders live through one instance and bakes through another.

Livegrade also offers the spatial-free variant as a **preview**: for a plugin that declares the property, the node's settings show a *Full Plugin Mode* / *Non-Spatial Effects Only* selector, and the second mode renders the viewer through a spatial-free instance as well, showing exactly what LUT-based outputs receive. The setting is a verification aid. It is not stored with the look, and a recalled look is always in *Full Plugin Mode*. During development it allows a direct comparison of the spatial-free variant against the full render.

For plugins that are purely color operations, such as film emulation, print emulation or tone mapping, declaring this property is recommended. It is what makes a look containing the plugin usable in a LUT-based workflow.

### Render thread safety

The host honors `kOfxImageEffectPluginRenderThreadSafety`:

| Declared value | How the host schedules renders |
|---|---|
| `kOfxImageEffectRenderUnsafe` | All instances of the plugin are serialized on one queue |
| `kOfxImageEffectRenderInstanceSafe` | One queue per instance; different instances may render in parallel |
| `kOfxImageEffectRenderFullySafe` | Treated like instance-safe |

`kOfxImageEffectRenderInstanceSafe` is the expected and best-tested case.

The host may hold **several instances of the same plugin at once**: one per node, per live video stream and per grading slot ([The live use case](#the-live-use-case)), instances kept alive briefly so they can be reused, and separate instances for spatial-free rendering ([Rendering without spatial awareness](#rendering-without-spatial-awareness-optional)). Instances must not share mutable state, and per-instance caches should be sized with that in mind.

### Parameters

Livegrade builds the node's user interface from the plugin's parameter definitions. The scalar types (numbers, booleans, choices including string choices, text and push buttons) each get a native control, and labels, hints, ranges, display ranges, digits, enabled and secret flags are honored. Groups (`kOfxParamPropParent`) become collapsible sections and are the way to structure a large parameter set; parameter pages are ignored. Multi-dimensional types (positions, sizes, colors) and custom or parametric parameters have no user interface: they keep their default value and are not stored in the look.

Parameter values are static per look: the host advertises no animation support and never issues keyframe calls. `instanceChanged` is fully supported, including push buttons, and any metadata or values the plugin changes in response are read back into the user interface immediately.

**Restoring a look.** When a look is loaded or recalled, Livegrade does not create a new instance with the stored values: it brings an existing instance, possibly one still holding another look's values, into the stored state. The values arrive as `instanceChanged` with `kOfxChangeUserEdited`, just like a user edit, so the plugin's change handlers run. If a handler sets other parameters in response (a preset menu filling its sliders), Livegrade writes the stored values again, so the look comes back as it was saved. A handler therefore has to accept a stored value that differs from the one it derived.

For parameter types or layout hints not covered here, see [Contact](#contact).

### Time

`kOfxPropTime` in the render action carries a frame number derived from the timecode of the frame being processed: it advances while a live signal runs or material plays, and stays constant while a frame is held. A plugin with time-varying behavior, such as animated grain, therefore animates during playback and holds still on a paused frame.

Renders without a frame context, such as stills, thumbnails and LUT creation, use time `0`, as do all non-render actions.

## Color management

The OpenFX node is currently **not** color-managed: the host declares `kOfxImageEffectColourManagementNone` and passes the image on exactly as the previous node produced it, without applying Livegrade's context colorspace. The input encoding therefore depends on where the user places the node in the chain. A plugin that expects a specific encoding should expose a source transfer function or colorspace parameter, as most film emulation plugins do. The user can then match it to the node's position.

## Debugging plugins

Livegrade writes a log file for every session to `~/Library/Logs/Livegrade Frontier`, named `com.pomfort.Livegrade7 <date>--<time>.log`.

The OFX host files its messages under the `PfnCoreOFX` subsystem. Warnings and errors are **always** written, with nothing to switch on: every action a plugin fails, and every host call a plugin makes that does not succeed, leaves a line. That is the first place to look when a plugin does not appear in the node's plugin menu, does not instantiate, or does not render.

### Tracing the host–plugin conversation

For a problem the warnings do not explain, the host can additionally log **every action it issues to the plugin and every suite call the plugin makes back into the host**, one line each. This is off by default and switched on with a user default:

```sh
defaults write com.pomfort.Livegrade7 PfnLogLevel "PfnCoreOFX:trace"
defaults write com.pomfort.Livegrade7 PULogDebugLogging -bool YES
```

`PfnLogLevel` takes a comma-separated list of `<subsystem>:<level>` pairs; the levels are `trace`, `debug`, `info`, `warning`, `error` and `off`, and the default for every subsystem is `warning`. `PULogDebugLogging` additionally persists debug output for all subsystems, which is the switch to use when Pomfort asks for a detailed log. The value is read once at launch, so **Livegrade has to be restarted** after changing it — the head of the new log file states what took effect:

```
I [...] <PfnCore> [...] PfnCore logging routed into PomfortLogging (PfnCoreOFX: trace)
```

Each traced line names the handle and property it refers to and carries the returned value, or the reason the call failed (`[...]` stands in for the timestamp and the thread):

```
D [...] <PfnCoreOFX> [...] OfxPlugin.render(effect instance 1, ObjectIdentifier(0x000000090703b700), (0, 0, 1920, 1080), true, false, 219590.0)
D [...] <PfnCoreOFX> [...] OfxPropertySuiteV1.propGetDouble(inArgs render, OfxPropTime[0]) -> 219590.0
D [...] <PfnCoreOFX> [...] OfxPropertySuiteV1.propGetInt(inArgs render, OfxImageEffectPropMetalTextureEnabled[0]) -> 1
W [...] <PfnCoreOFX> [...] OfxPropertySuiteV1.propGetPointer(inArgs render, OfxImageEffectPropCudaStream[0]) failed: no such property — inArgs render does not hold OfxImageEffectPropCudaStream.
D [...] <PfnCoreOFX> [...] OfxImageEffectSuiteV1.clipGetImage(Output, t=219590.0) -> image 8213539410375725489, (0, 0, 1920, 1080)
```

Switching the trace off again leaves the regular log, including its warnings, in place:

```sh
defaults delete com.pomfort.Livegrade7 PfnLogLevel
defaults delete com.pomfort.Livegrade7 PULogDebugLogging
```

> [!IMPORTANT]
> A trace logs several lines per rendered frame and per instance, so a running live signal fills a log file within seconds and pushes older files out. Switch it on for one reproduction, not for a working session.

## Changelog

### Unreleased

* Documented how a look is restored onto a plugin instance ([Parameters](#parameters)).

### 1.2.1

* Documented the deprecated workaround by which Livegrade does not yet let the texture's pixel format follow the declared depth in every case: a plugin that declares `kOfxBitDepthFloat` alone is handed a half-float texture declared as float, since the declared depth only follows the texture for a depth the plugin listed. Such a plugin has to read the format off the `MTLTexture`. A future version of Livegrade might remove the workaround and convert instead, at a cost per render, so we recommend declaring `kOfxBitDepthHalf` to keep full performance either way ([Metal textures and coordinates](#metal-textures-and-coordinates-required)).

### 1.2

* The example plugin is renamed from MetalGain to [MetalTextureGain](examples/MetalTextureGain), including its identifier (`com.pomfort.MetalTextureGainExample`), since it demonstrates the texture handover only. Hosts see it as a new plugin; looks made with the old example do not carry over.
* The extension is documented as in the standard change proposal to OpenFX (#NNN): `kOfxImageEffectPropMetalTextureSupported` is a capability independent of `kOfxImageEffectPropMetalRenderSupported`, and the texture's pixel format follows the declared depth and components. The bundled support library uses the hook names of that proposal (`processImagesMetalTexture()`, `processImagesMetal()`).
* The example bundles the proposal's `ofxGPURender.h` and `ofxImageEffect.h`, which define the two Metal texture properties. The proposal has no `"needed"` value for `kOfxImageEffectPropMetalTextureSupported`; `ofxMetalTexture.h` follows.

### 1.1

* Images declare the pixel depth of the texture they hand over: `kOfxBitDepthHalf` for the half-float textures the host renders by default, `kOfxBitDepthFloat` for a float texture. A plugin sizes its kernels from `kOfxImageEffectPropPixelDepth` instead of reading the format off the `MTLTexture`, which was necessary while Livegrade Frontier declared `kOfxBitDepthFloat` for every texture up to and including 7.2.2 ([Metal textures and coordinates](#metal-textures-and-coordinates-required)).
* The host announces no clip change. Clip-derived state has to be established in `createInstance` and kept current from `changedParam`; a plugin that relies on `changedClip` alone comes up in a state this host never corrects ([Host capabilities](#host-capabilities)).
* Documented the log Livegrade writes for every session, and the trace that logs every action the host issues and every suite call a plugin makes ([Debugging plugins](#debugging-plugins)).
* The [example plugin](examples/MetalTextureGain) declares both pixel depths and implements no `changedClip`.

### 1.0

Initial documentation of Livegrade's OpenFX host, with the [MetalTextureGain example plugin](examples/MetalTextureGain).

## Contact

For questions about the host, or for a plugin that does not behave as expected in Livegrade, write to [contact@pomfort.com](mailto:contact@pomfort.com).
