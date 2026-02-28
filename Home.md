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
- [ ] [Support Music](https://github.com/damontecres/Wholphin/issues/1)
- [ ] [Support Music Videos](https://github.com/damontecres/Wholphin/issues/267)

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
- [ ] [In-app screensaver](https://github.com/damontecres/Wholphin/issues/230)
- [ ] [Sync play support](https://github.com/damontecres/Wholphin/issues/203)

## [Gathering app logs](https://github.com/damontecres/Wholphin/wiki/Gathering-app-logs)

## Differences in distribution

There are no significant feature differences between GitHub releases and app store releases, such as on Google Play or Amazon AppStore, but there are a few technical differences:

1. The GitHub release can update itself and app store releases cannot since the app stores handles updates
2. App store releases may be delayed versus GitHub stable releases because the app stores have extra review steps
3. Google Play releases are restricted to Android TV devices which are certified by Google and include the "Leanback" feature
4. Amazon AppStore releases are restricted to Fire TV devices
5. GitHub releases can be installed on _any_ Android device with the minimum OS version
    - This is to allow some inexpensive TV boxes that are not certified by Google, but would still be compatible
    - However, Wholphin is only usable with a TV remote or game controller, touch input only devices will not work!
