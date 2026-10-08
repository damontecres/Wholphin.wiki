## Getting started

See [install instructions](https://github.com/damontecres/Wholphin?tab=readme-ov-file#installation)

Downloader Code (latest release): `8668671`

Downloader Code (develop release): `2505973`

## Tips & Tricks

- On any grid page, such as library or TV guide, you can jump to the top by pressing Back
    - You can jump back to where you were by pressing & holding Back
- You can long click on a card to see a context menu of options
- You can click on the overview text to see metadata about the file

## ExoPlayer vs MPV

### MPV
 
#### Pros
- Direct play pretty much everything
- Significantly better subtitle support, particularly ASS
- Easy subtitle offset adjustments
- Huge amount of [configuration options](https://mpv.io/manual/stable/#options) to control many aspects of playback

#### Cons
- Cannot play HDR content on Android
- Always decodes audio and outputs PCM
    - So older TVs without eARC will be limited to stereo
    - Loss of "spatial" audio
- Can be temperamental, Wholphin's implementation is probably more prone to bugs than ExoPlayer

### ExoPlayer

#### Pros
- Supports HDR playback
- Supports audio passthrough
- Supports DRM content
- Battle tested & backed by Google

#### Cons
- Doesn't support some codecs or containers, especially older or proprietary ones, such as avi, divx, wmv
- ASS subtitle support is limited (#569 will help greatly)

## Roadmap

### Core functionality
- ✅ Support Movies
- ✅ Support TV Shows
- ✅ Play version
- ✅ Remember chosen audio & subtitle tracks
- ✅ [Pass out protection](https://github.com/damontecres/Wholphin/issues/7)
- ✅ [Support Live TV & DVR](https://github.com/damontecres/Wholphin/issues/2)
- ✅ Support photos & albums
- ✅ [Support Music](https://github.com/damontecres/Wholphin/issues/1)
- ✅ [Support Music Videos](https://github.com/damontecres/Wholphin/issues/267)

### UI/UX Improvements
- ✅ Nav drawer customization
- ✅ [Subtitle styling](https://github.com/damontecres/Wholphin/issues/11)
- ✅ [Filter libraries](https://github.com/damontecres/Wholphin/issues/13)
- ✅ [Smart audio & subtitle track choices](https://github.com/damontecres/Wholphin/issues/378)
- ✅ [Profile PIN protection](https://github.com/damontecres/Wholphin/issues/268)
- ✅ [Customize home page](https://github.com/damontecres/Wholphin/issues/399)

### Other
- ✅ Remote control
- ✅ [Option to override direct play](https://github.com/damontecres/Wholphin/issues/97)
- ✅ [Alternative player backends](https://github.com/damontecres/Wholphin/issues/14)
- ✅ [Jellyseerr support](https://github.com/damontecres/Wholphin/issues/233)
- ✅ [In-app screensaver](https://github.com/damontecres/Wholphin/issues/230)
- [ ] [Sync play support](https://github.com/damontecres/Wholphin/issues/203)

## [Gathering app logs](https://github.com/damontecres/Wholphin/wiki/Gathering-app-logs)

Click above to see how to gather the app logs

## [Experiment settings](https://github.com/damontecres/Wholphin/wiki/Experimental-settings)

Some settings are "experimental" and may cause instabilities.

## Differences in distribution

There are some feature differences between GitHub releases and app store releases, such as on Google Play or Amazon AppStore. Additionally, app store updates typically take a couple extra days before they are available.

| | Seerr integration | In-app updates | Supported devices | 
| - | - | - | - |
| [GitHub](https://github.com/damontecres/Wholphin/releases/latest/) | ✅ | ✅ | ❎ most Android and Fire TV devices |
| [Google Play](https://play.google.com/store/apps/details?id=com.github.damontecres.wholphin) | ✅ | ❌ | ✅ Certified Android TV or Google TV only |
| [Amazon AppStore](https://www.amazon.com/gp/product/B0G8RQQR9T/ref=mas_pm_wholphin) | ❌ | ❌ | ✅ Fire TV only, not Vega OS |

1. Google Play releases are restricted to Android TV devices which are certified by Google and include the "Leanback" feature
2. Amazon AppStore releases are restricted to Fire TV devices. Vega OS is not supported!
3. GitHub releases can be installed on _any_ Android device with the minimum OS version
    - This allows installing on some inexpensive TV boxes that are not certified by Google, but are otherwise compatible
    - Wholphin is only usable with a TV remote or game controller, touch input will not work!
