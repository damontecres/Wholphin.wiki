## Description

Experimental settings or features were introduced in [#1624](https://github.com/damontecres/Wholphin/pull/1624).

These settings may cause instabilities or may need further testing. The experimental settings may be changed or removed any time. Also, the developers won't provide much support if using them.

Generally, experimental settings are tweaks to playback that the majority of users don't need.

## Current experimental settings

Note: Some of these may only be available in develop builds! See the linked pull requests for details.

|Name|PR|Description|
|-|-|-|
|Video tunneling|[#1624](https://github.com/damontecres/Wholphin/pull/1624)|Enable [video tunneling](https://developer.android.com/media/media3/exoplayer/track-selection#tunneling) which may be more efficient
|Prefer Dolby Vision over HDR10+|[#1876](https://github.com/damontecres/Wholphin/pull/1876)| Forces media with both DV & HDR10+ metadata to only use DV to workaround some SoCs (incorrectly) preferring HDR10+
|Prefer AC3 for surround audio| [#947](https://github.com/damontecres/Wholphin/pull/947) | Transcode audio with >2 channels to AC3, usually for HDMI ARC w/ limited bandwidth
|Disable Audio offloading|[#1564](https://github.com/damontecres/Wholphin/pull/1564)|Disables audio offloading, ie disabling handling audio via the device's DSP hardware. This may fix audio playback issues on certain devices

